# PD 实例各 rank 指标说明

**采集对象**　Prefill（P）和 Decode（D）实例各 rank 的 `/metrics`，以及 Prometheus 抓取这些目标时生成的指标。[原始清单](./metrics-final.txt)共 153 个不同的指标名。表中序号可直接跳转到原文件对应行。

**资料范围**　清单只包含序号和名称，没有采样值、标签集、桶边界或部署版本。因此无法从这份清单推算任一 rank 的吞吐量、延迟或命中率，也不能确定每个 rank 都暴露相同的指标。下文的标签和条件来自参考实现，现场请以对应进程的 `# HELP`、`# TYPE` 和实际样本为准。

**版本依据**　本文按 [vLLM 5ad6aec7](https://github.com/vllm-project/vllm/tree/5ad6aec7fc14c6af16302c1d8d749b30af0561f8) 和 [vLLM Ascend 2a2dbede](https://github.com/vllm-project/vllm-ascend/tree/2a2dbede8683dbc70e1d64dc76d19d866e02ca90) 的定义与更新逻辑解释推理指标。HTTP 和进程指标参考 [FastAPI Instrumentator 8.0.2](https://github.com/trallnag/prometheus-fastapi-instrumentator/tree/v8.0.2) 与 [Prometheus Python 客户端 0.22.0](https://github.com/prometheus/client_python/tree/v0.22.0)。这些版本用于核对实现，实际部署版本未知。

## 先看这份清单

| 来源 | 指标名数量 | 适合回答的问题 |
|---|---:|---|
| vLLM 推理引擎及前端 | 114 | 哪个实例在排队？首 token 等待时间有多长？有多少输入 token 复用了缓存？ |
| vLLM Ascend 的 AscendStore 连接器 | 8 | 每次读取涉及多少个 Key？读取耗时多长？有多少 KV 块引用等待释放？ |
| HTTP 服务 | 16 | 哪些路由处理了请求？状态码和接口延迟如何分布？ |
| 服务进程与 Python 运行时 | 10 | 进程使用了多少 CPU 时间、内存和文件描述符？垃圾回收是否频繁？ |
| Prometheus 抓取 | 5 | 本次抓取是否成功？抓取耗时多少？保留了多少样本？ |

前两组共有 122 个以 `vllm:` 开头的指标名。一个指标名可以对应多条时间序列。例如，同一个 `_bucket` 名称可以按 `le`、模型和引擎产生多条序列。

**按角色排查**　P 侧首 token 变慢时，可对照排队耗时、预填充耗时和实际计算 KV 的 token 数。D 侧输出变慢时，可对照相邻输出间隔、生成吞吐量和 KV 加载等待数。跨实例比较时应尽量选择输入、输出长度相近的请求。

**查阅顺序**　[调度](#scheduling) · [延迟](#latency) · [token 统计](#tokens) · [缓存](#cache) · [AscendStore](#ascend) · [采样参数](#sampling) · [推测解码与工具调用](#spec) · [单卡估算](#perf) · [HTTP](#http) · [进程与 Python](#runtime) · [抓取](#scrape) · [PromQL 示例](#queries)

### 如何读表

- **定位到 rank**　先从 Prometheus 的目标配置确认 `job`、`instance` 对应哪个 P 或 D 实例、哪个 rank。vLLM 的引擎指标通常另带 `model_name` 和 `engine`，其中 `engine` 是引擎索引。不能直接把它当成物理卡号或全局 rank。确认是否有多个端点重复上报同一引擎后再聚合。[引擎标签][L513-520] [抓取标签][jobs]
- **当前值和累计量**　`gauge` 表示当前状态，`counter` 累计事件或工作量，进程重启后可能归零。看速率时先对每条计数器使用 `rate`，再按目标维度聚合。下文的 B 表示字节，s 表示秒。[指标类型][types] [查询函数][functions]
- **经典直方图**　`_bucket{le="x"}` 累计观测值小于或等于 x 的次数。桶之间有包含关系，不能相加。`_count` 是总观测次数，等于 `+Inf` 桶。`_sum` 是所有观测值之和。取均值时用同一时间窗口的总和增量除以次数增量。[直方图][hist] [导出实现][Y640-654]
- **摘要和创建时间**　两个 HTTP 大小摘要以计数和总和记录观测结果，不提供分位数。清单中的 45 个 `_created` 都是指标实例的创建时间戳，按 Unix 秒读取。客户端可关闭这类序列，不能用于计算业务耗时。[摘要][summary] [创建时间][created]

<a id="scheduling"></a>

## 1. 调度、排队与请求结果

请求积压时，先对照同一引擎的运行数和等待数，再按 `reason` 查看等待原因。异步 KV 加载的 `stage` 提供了另一种观察等待请求的方式，不能再加到等待总数上。

| 指标名 | 清单序号 | 类型与单位 | 统计口径与解读 | 源码与文档 |
|---|---:|---|---|---|
| `vllm:num_requests_running` | [113](./metrics-final.txt#L113) | gauge · 请求 | 当前在调度器运行队列中的请求数。按引擎观察并发量，不能据此推算每秒完成量。 | [定义][L540-550] [更新][L1161-1176] |
| `vllm:num_requests_waiting` | [68](./metrics-final.txt#L68) | gauge · 请求 | 当前等待处理的请求总数，包含常规等待队列和本轮暂时跳过的队列。 | [更新][L1167-1177] |
| `vllm:num_requests_waiting_by_reason` | [53](./metrics-final.txt#L53) | gauge · 请求 | `reason="capacity"` 表示等待调度容量，`deferred` 表示受 KV 传输、LoRA 预算等条件限制。两项之和对应等待总数。 | [定义][L561-581] [更新][L1167-1177] |
| `vllm:num_requests_kv_fetch_by_stage` | [112](./metrics-final.txt#L112) | gauge · 请求 | KV 消费端按 `stage` 统计异步加载。`waiting_to_start` 表示尚未开始，`in_progress` 表示加载中，`completed_waiting` 表示已加载但仍未运行。 | [定义][L585-605] [更新][L1178-1182] |
| `vllm:engine_sleep_state` | [19](./metrics-final.txt#L19) | gauge · 状态位 | 查看取值为 1 的序列。`sleep_state="awake"` 表示唤醒，`"weights_offloaded"` 表示一级休眠，`"discard_all"` 表示二级休眠。 | [状态][L1349-1366] |
| `vllm:admission_rejections_total` | [131](./metrics-final.txt#L131) | counter · 次 | 因队列限制而拒绝的准入尝试次数，按 `model_name` 与 `reason` 区分。请求重试可能再次计数。 | [定义][L858-873] [更新][L1346-1347] |
| `vllm:admission_rejections_created` | [60](./metrics-final.txt#L60) | gauge · Unix 秒 | 准入拒绝计数器的创建时间戳。 | [导出][Y280-317] |
| `vllm:request_success_total` | [7](./metrics-final.txt#L7) | counter · 请求 | 请求结束时按 `finished_reason` 计数。应区分 `stop`、`length`、`abort`、`error` 等原因，直接求和不能得到 HTTP 2xx 请求数。 | [计数][L1303-1309] [标签][L823-833] [枚举][R77-98] |
| `vllm:request_success_created` | [50](./metrics-final.txt#L50) | gauge · Unix 秒 | 请求结束计数器的创建时间戳。 | [导出][Y280-317] |
| `vllm:num_preemptions_total` | [125](./metrics-final.txt#L125) | counter · 次 | 调度器累计记录的请求抢占次数。同一请求每遭抢占一次就计一次。 | [调度][Q2084-2093] [上报][L1160-1164] |
| `vllm:num_preemptions_created` | [111](./metrics-final.txt#L111) | gauge · Unix 秒 | 调度抢占计数器的创建时间戳。 | [导出][Y280-317] |
| `vllm:request_num_preemptions_bucket` | [98](./metrics-final.txt#L98) | histogram 桶 · 请求 | 已结束的请求中，抢占次数不超过 `le` 的累计请求数。 | [事件][S605-615] [上报][L1322-1324] |
| `vllm:request_num_preemptions_count` | [69](./metrics-final.txt#L69) | histogram 计数 · 请求 | 进入抢占统计的已结束请求数，包含零次抢占。 | [事件][S605-615] [上报][L1322-1324] |
| `vllm:request_num_preemptions_sum` | [78](./metrics-final.txt#L78) | histogram 总和 · 次 | 请求结束时才累加该请求的抢占次数，与调度器实时记录的时间可能不同。 | [事件][S605-615] [上报][L1322-1324] |
| `vllm:request_num_preemptions_created` | [120](./metrics-final.txt#L120) | gauge · Unix 秒 | 单请求抢占次数直方图的创建时间戳。 | [导出][Y640-654] |

<a id="latency"></a>

## 2. 首 token、排队与各阶段延迟

**首 token 延迟**（TTFT）从请求到达服务端计时，预填充耗时则从首次调度计时。**相邻输出间隔**（ITL）按输出事件采样，**每个输出 token 的平均耗时**（TPOT）先按请求计算。一次输出带多个 token 时，这两个分布的样本权重不同。[计时实现][S538-591] [结束统计][S625-648]

在 PD 分离部署中，P 侧和 D 侧分别记录本地请求的时间。要还原一次用户请求的完整时延，需要网关计时或能关联同一请求的追踪数据。不能把两端各自的 P95 直接相加。

| 指标名 | 清单序号 | 类型与单位 | 统计口径与解读 | 源码与文档 |
|---|---:|---|---|---|
| `vllm:time_to_first_token_seconds_bucket` | [90](./metrics-final.txt#L90) | histogram 桶 · 请求 | 服务端收到请求后，在 `le` 秒内处理首个输出的累计请求数。 | [计时][S534-556] [采样][L1298-1301] |
| `vllm:time_to_first_token_seconds_count` | [42](./metrics-final.txt#L42) | histogram 计数 · 请求 | 已记录首个输出的请求数。请求仍在解码时也可贡献样本。 | [计时][S534-556] [采样][L1298-1301] |
| `vllm:time_to_first_token_seconds_sum` | [13](./metrics-final.txt#L13) | histogram 总和 · s | 首 token 延迟累计秒数，含首次调度前的等待。 | [计时][S534-556] [采样][L1298-1301] |
| `vllm:time_to_first_token_seconds_created` | [58](./metrics-final.txt#L58) | gauge · Unix 秒 | 首 token 延迟直方图的创建时间戳。 | [导出][Y640-654] |
| `vllm:inter_token_latency_seconds_bucket` | [145](./metrics-final.txt#L145) | histogram 桶 · 次 | 同一请求在首个输出之后，相邻两次引擎输出时间间隔不超过 `le` 秒的累计次数。 | [计时][S584-591] [采样][L1298-1301] |
| `vllm:inter_token_latency_seconds_count` | [147](./metrics-final.txt#L147) | histogram 计数 · 次 | 已观测的相邻输出间隔数。首个输出不产生间隔。 | [计时][S584-591] [采样][L1298-1301] |
| `vllm:inter_token_latency_seconds_sum` | [61](./metrics-final.txt#L61) | histogram 总和 · s | 各次输出间隔的累计秒数，长输出请求通常贡献更多个间隔。 | [计时][S584-591] [采样][L1298-1301] |
| `vllm:inter_token_latency_seconds_created` | [102](./metrics-final.txt#L102) | gauge · Unix 秒 | 相邻输出间隔直方图的创建时间戳。 | [导出][Y640-654] |
| `vllm:request_time_per_output_token_seconds_bucket` | [88](./metrics-final.txt#L88) | histogram 桶 · 请求 | 单请求 TPOT 不超过 `le` 秒的累计请求数。计算公式为 `解码耗时 / (生成 token 数 − 1)`，生成量不超过 1 时记 0。 | [计算][S643-648] [采样][L1338-1340] |
| `vllm:request_time_per_output_token_seconds_count` | [64](./metrics-final.txt#L64) | histogram 计数 · 请求 | 参与 TPOT 统计的已结束请求数，每个请求贡献一个样本。 | [计算][S643-648] [采样][L1338-1340] |
| `vllm:request_time_per_output_token_seconds_sum` | [44](./metrics-final.txt#L44) | histogram 总和 · s/token | 逐请求 TPOT 之和。用同期增量除以 `_count` 的增量，得到按请求等权的平均 TPOT。 | [计算][S643-648] [采样][L1338-1340] |
| `vllm:request_time_per_output_token_seconds_created` | [135](./metrics-final.txt#L135) | gauge · Unix 秒 | 单请求 TPOT 直方图的创建时间戳。 | [导出][Y640-654] |

### 请求结束时记录的阶段耗时

| 指标名 | 清单序号 | 类型与单位 | 统计口径与解读 | 源码与文档 |
|---|---:|---|---|---|
| `vllm:request_queue_time_seconds_bucket` | [2](./metrics-final.txt#L2) | histogram 桶 · 请求 | 从入队到首次调度的等待时间不超过 `le` 秒的累计请求数。 | [计时][S625-633] [采样][L1307-1315] |
| `vllm:request_queue_time_seconds_count` | [29](./metrics-final.txt#L29) | histogram 计数 · 请求 | 已结束并记录排队耗时的请求数，不能用它读取当前队列长度。 | [计时][S625-633] [采样][L1307-1315] |
| `vllm:request_queue_time_seconds_sum` | [63](./metrics-final.txt#L63) | histogram 总和 · s | 这些请求首次调度前的累计排队秒数。 | [计时][S625-633] [采样][L1307-1315] |
| `vllm:request_queue_time_seconds_created` | [99](./metrics-final.txt#L99) | gauge · Unix 秒 | 排队耗时直方图的创建时间戳。 | [导出][Y640-654] |
| `vllm:request_prefill_time_seconds_bucket` | [149](./metrics-final.txt#L149) | histogram 桶 · 请求 | 首次调度到第一个 token 输出的耗时不超过 `le` 秒的累计请求数。 | [计时][S628-636] [采样][L1312-1318] |
| `vllm:request_prefill_time_seconds_count` | [119](./metrics-final.txt#L119) | histogram 计数 · 请求 | 已结束并记录预填充耗时的请求数。 | [计时][S628-636] [采样][L1312-1318] |
| `vllm:request_prefill_time_seconds_sum` | [95](./metrics-final.txt#L95) | histogram 总和 · s | 预填充阶段累计秒数，包含阶段内抢占导致的等待。 | [计时][S628-636] [采样][L1312-1318] |
| `vllm:request_prefill_time_seconds_created` | [43](./metrics-final.txt#L43) | gauge · Unix 秒 | 预填充耗时直方图的创建时间戳。 | [导出][Y640-654] |
| `vllm:request_decode_time_seconds_bucket` | [76](./metrics-final.txt#L76) | histogram 桶 · 请求 | 首个到最后一个 token 输出的间隔不超过 `le` 秒的累计请求数。 | [计时][S635-648] [采样][L1316-1321] |
| `vllm:request_decode_time_seconds_count` | [55](./metrics-final.txt#L55) | histogram 计数 · 请求 | 已结束并记录解码耗时的请求数，单 token 输出可贡献零时长样本。 | [计时][S635-648] [采样][L1316-1321] |
| `vllm:request_decode_time_seconds_sum` | [77](./metrics-final.txt#L77) | histogram 总和 · s | 解码阶段累计秒数，包含阶段内发生抢占的时间。 | [计时][S635-648] [采样][L1316-1321] |
| `vllm:request_decode_time_seconds_created` | [48](./metrics-final.txt#L48) | gauge · Unix 秒 | 解码耗时直方图的创建时间戳。 | [导出][Y640-654] |
| `vllm:request_inference_time_seconds_bucket` | [27](./metrics-final.txt#L27) | histogram 桶 · 请求 | 从首次调度到最后一次输出的耗时不超过 `le` 秒的累计请求数。 | [计时][S631-641] [采样][L1313-1321] |
| `vllm:request_inference_time_seconds_count` | [73](./metrics-final.txt#L73) | histogram 计数 · 请求 | 已结束并记录推理耗时的请求数。 | [计时][S631-641] [采样][L1313-1321] |
| `vllm:request_inference_time_seconds_sum` | [16](./metrics-final.txt#L16) | histogram 总和 · s | 预填充与解码阶段的累计秒数，不含首次调度前的排队时间。 | [计时][S631-641] [采样][L1313-1321] |
| `vllm:request_inference_time_seconds_created` | [105](./metrics-final.txt#L105) | gauge · Unix 秒 | 推理耗时直方图的创建时间戳。 | [导出][Y640-654] |
| `vllm:e2e_request_latency_seconds_bucket` | [115](./metrics-final.txt#L115) | histogram 桶 · 请求 | 服务端收到请求后，在 `le` 秒内记录请求结束的累计请求数。 | [计时][S617-629] [采样][L1303-1312] |
| `vllm:e2e_request_latency_seconds_count` | [26](./metrics-final.txt#L26) | histogram 计数 · 请求 | 已记录服务端端到端延迟的请求数。 | [计时][S617-629] [采样][L1303-1312] |
| `vllm:e2e_request_latency_seconds_sum` | [104](./metrics-final.txt#L104) | histogram 总和 · s | 这些请求在本服务内的累计耗时。客户端网络耗时需另行测量。 | [计时][S617-629] [采样][L1303-1312] |
| `vllm:e2e_request_latency_seconds_created` | [22](./metrics-final.txt#L22) | gauge · Unix 秒 | 服务端请求延迟直方图的创建时间戳。 | [导出][Y640-654] |

<a id="tokens"></a>

## 3. 输入、输出与迭代工作量

输入 token 总量包含缓存复用部分。评估模型实际承担的预填充工作量时，可查看 `source="local_compute"`。统计每轮工作量时，参考实现把本轮本地计算的输入 token 和新生成的 token 相加。[输入来源][S456-501] [迭代统计][L1276-1290]

| 指标名 | 清单序号 | 类型与单位 | 统计口径与解读 | 源码与文档 |
|---|---:|---|---|---|
| `vllm:prompt_tokens_total` | [47](./metrics-final.txt#L47) | counter · token | 累计输入 token 数，含本地计算、本地缓存命中和外部 KV 传入的部分。 | [汇总][S529-532] [上报][L1276-1283] |
| `vllm:prompt_tokens_created` | [96](./metrics-final.txt#L96) | gauge · Unix 秒 | 输入 token 计数器的创建时间戳。 | [导出][Y280-317] |
| `vllm:prompt_tokens_by_source_total` | [84](./metrics-final.txt#L84) | counter · token | 按 `source` 累计。`local_compute` 是本地计算量，`local_cache_hit` 是本地缓存复用量，`external_kv_transfer` 是外部 KV 复用量。 | [来源][S456-501] [上报][L1276-1283] |
| `vllm:prompt_tokens_by_source_created` | [6](./metrics-final.txt#L6) | gauge · Unix 秒 | 分来源输入 token 计数器的创建时间戳。 | [导出][Y280-317] |
| `vllm:prompt_tokens_cached_total` | [36](./metrics-final.txt#L36) | counter · token | 预填充时因缓存复用而跳过计算的输入 token 总数。包含本地缓存命中和外部 KV 传入。 | [计算][S483-490] [上报][L1276-1284] |
| `vllm:prompt_tokens_cached_created` | [67](./metrics-final.txt#L67) | gauge · Unix 秒 | 输入缓存复用计数器的创建时间戳。 | [导出][Y280-317] |
| `vllm:prompt_tokens_cached_by_source_total` | [5](./metrics-final.txt#L5) | counter · token | 在调度查询时按 `source` 累计命中量，来源包括 `device`、`host`、`disk`、`p2p` 和 `external_unspecified`。与预填充输出时的计数可能有时间差。 | [层级][C10-24] [计数][L1191-1207] |
| `vllm:prompt_tokens_cached_by_source_created` | [142](./metrics-final.txt#L142) | gauge · Unix 秒 | 分层缓存命中计数器的创建时间戳。 | [导出][Y280-317] |
| `vllm:generation_tokens_total` | [23](./metrics-final.txt#L23) | counter · token | 引擎累计新生成的 token 数。用同一目标上的每秒增量衡量生成吞吐量。 | [生成][S547-558] [上报][L1284-1290] |
| `vllm:generation_tokens_created` | [117](./metrics-final.txt#L117) | gauge · Unix 秒 | 输出 token 计数器的创建时间戳。 | [导出][Y280-317] |
| `vllm:iteration_tokens_total_bucket` | [151](./metrics-final.txt#L151) | histogram 桶 · 轮 | 单次迭代的本地预填充与新生成 token 数之和不超过 `le` 的累计迭代次数。 | [定义][L901-909] [计算][L1287-1290] |
| `vllm:iteration_tokens_total_count` | [24](./metrics-final.txt#L24) | histogram 计数 · 轮 | 记录过工作量的迭代次数。名称中间的 `total` 属于直方图名称。 | [定义][L901-909] [计算][L1287-1290] |
| `vllm:iteration_tokens_total_sum` | [103](./metrics-final.txt#L103) | histogram 总和 · token | 各次迭代处理的 token 数之和，不含复用缓存而跳过计算的输入 token。 | [定义][L901-909] [计算][L1287-1290] |
| `vllm:iteration_tokens_total_created` | [141](./metrics-final.txt#L141) | gauge · Unix 秒 | 迭代工作量直方图的创建时间戳。 | [导出][Y640-654] |

### 每条请求的 token 数

| 指标名 | 清单序号 | 类型与单位 | 统计口径与解读 | 源码与文档 |
|---|---:|---|---|---|
| `vllm:request_prompt_tokens_bucket` | [28](./metrics-final.txt#L28) | histogram 桶 · 请求 | 输入长度不超过 `le` 个 token 的累计请求数，命中缓存的部分也计入长度。 | [结束][S649-665] [采样][L1332-1337] |
| `vllm:request_prompt_tokens_count` | [15](./metrics-final.txt#L15) | histogram 计数 · 请求 | 已结束且记录了输入长度的请求数。 | [结束][S649-665] [采样][L1332-1337] |
| `vllm:request_prompt_tokens_sum` | [109](./metrics-final.txt#L109) | histogram 总和 · token | 这些请求的输入 token 总数，在请求结束时累计。 | [结束][S649-665] [采样][L1332-1337] |
| `vllm:request_prompt_tokens_created` | [146](./metrics-final.txt#L146) | gauge · Unix 秒 | 请求输入长度直方图的创建时间戳。 | [导出][Y640-654] |
| `vllm:request_generation_tokens_bucket` | [114](./metrics-final.txt#L114) | histogram 桶 · 请求 | 实际生成长度不超过 `le` 个 token 的累计请求数。 | [生成][S547-558] [采样][L1332-1337] |
| `vllm:request_generation_tokens_count` | [81](./metrics-final.txt#L81) | histogram 计数 · 请求 | 已结束且记录了生成长度的请求数。 | [生成][S547-558] [采样][L1332-1337] |
| `vllm:request_generation_tokens_sum` | [133](./metrics-final.txt#L133) | histogram 总和 · token | 已结束请求实际生成的 token 总数。仍在生成的请求可先影响 `vllm:generation_tokens_total`。 | [生成][S547-558] [采样][L1332-1337] |
| `vllm:request_generation_tokens_created` | [137](./metrics-final.txt#L137) | gauge · Unix 秒 | 请求输出长度直方图的创建时间戳。 | [导出][Y640-654] |
| `vllm:request_prefill_kv_computed_tokens_bucket` | [1](./metrics-final.txt#L1) | histogram 桶 · 请求 | 每条请求中需要计算 KV 的输入 token 数不超过 `le` 的累计请求数。 | [计算][L1325-1331] |
| `vllm:request_prefill_kv_computed_tokens_count` | [150](./metrics-final.txt#L150) | histogram 计数 · 请求 | 已结束且记录了预填充 KV 计算量的请求数。 | [计算][L1325-1331] |
| `vllm:request_prefill_kv_computed_tokens_sum` | [49](./metrics-final.txt#L49) | histogram 总和 · token | 对每条请求从输入长度中扣除缓存 token 数，再累加。缓存计数为负时按零扣除。 | [计算][L1325-1331] |
| `vllm:request_prefill_kv_computed_tokens_created` | [17](./metrics-final.txt#L17) | gauge · Unix 秒 | 预填充 KV 计算量直方图的创建时间戳。 | [导出][Y640-654] |

<a id="cache"></a>

## 4. KV 缓存与前缀复用

**占用率**衡量当前分配的 KV 缓存空间。**命中率**衡量一定时间内查询的 token 中有多少命中缓存。调度器分别统计本地与外部查询，发生过抢占的请求进入单独的内部计数。计算各层命中率时，应使用各自的查询量作分母。[记录规则][S139-170] [上报路径][L1182-1207]

| 指标名 | 清单序号 | 类型与单位 | 统计口径与解读 | 源码与文档 |
|---|---:|---|---|---|
| `vllm:kv_cache_usage_perc` | [38](./metrics-final.txt#L38) | gauge · 比例 | 引擎 KV 缓存当前使用比例。0.8 表示 80%，1 表示用满。与 Mooncake Master 管理的共享内存池分开统计。 | [定义][L633-642] [更新][L1178-1182] |
| `vllm:prefix_cache_queries_total` | [152](./metrics-final.txt#L152) | counter · token | 本地前缀查询累计涉及的 token 数。跳过本地查找的请求不计入该查询量。 | [查找][K306-315] [计数][L1184-1189] |
| `vllm:prefix_cache_queries_created` | [46](./metrics-final.txt#L46) | gauge · Unix 秒 | 本地前缀查询计数器的创建时间戳。 | [导出][Y280-317] |
| `vllm:prefix_cache_hits_total` | [126](./metrics-final.txt#L126) | counter · token | 本地前缀缓存累计命中的 token 数。用命中量增量除以同期本地查询量增量，即可得到本地前缀命中率。 | [查找][K306-315] [计数][L1184-1189] |
| `vllm:prefix_cache_hits_created` | [4](./metrics-final.txt#L4) | gauge · Unix 秒 | 本地前缀命中计数器的创建时间戳。 | [导出][Y280-317] |
| `vllm:external_prefix_cache_queries_total` | [86](./metrics-final.txt#L86) | counter · token | KV 连接器查询的 token 数。参考调度路径用请求 token 数减去本地命中的 token 数，得到外部查询量。 | [调度][Q1368-1375] [计数][L1196-1207] |
| `vllm:external_prefix_cache_queries_created` | [75](./metrics-final.txt#L75) | gauge · Unix 秒 | 外部前缀查询计数器的创建时间戳。 | [导出][Y280-317] |
| `vllm:external_prefix_cache_hits_total` | [124](./metrics-final.txt#L124) | counter · token | 连接器报告可从外部复用的 token 数。判断实际读取是否成功还需查看传输结果。 | [调度][Q1704-1717] [计数][L1196-1207] |
| `vllm:external_prefix_cache_hits_created` | [80](./metrics-final.txt#L80) | gauge · Unix 秒 | 外部前缀命中计数器的创建时间戳。 | [导出][Y280-317] |
| `vllm:mm_cache_queries_total` | [108](./metrics-final.txt#L108) | counter · 个条目 | 多模态缓存累计查找的数据条目数。一个请求可包含多个条目。 | [条目][S174-186] [计数][L1255-1257] |
| `vllm:mm_cache_queries_created` | [123](./metrics-final.txt#L123) | gauge · Unix 秒 | 多模态缓存查询计数器的创建时间戳。 | [导出][Y280-317] |
| `vllm:mm_cache_hits_total` | [140](./metrics-final.txt#L140) | counter · 个条目 | 多模态缓存累计命中的条目数。用同期多模态查询条目数作分母。 | [条目][S174-186] [计数][L1255-1257] |
| `vllm:mm_cache_hits_created` | [110](./metrics-final.txt#L110) | gauge · Unix 秒 | 多模态缓存命中计数器的创建时间戳。 | [导出][Y280-317] |

<a id="ascend"></a>

## 5. AscendStore 读取与延迟释放

一次推理请求可能触发多个 worker 读取，每次读取又可携带多个 Key。参考实现先记录非逐层加载操作的耗时和 Key 数，再检查返回结果。因此这两个统计量都可能包含返回错误的调用。需要核对存储侧统计时可查阅 [Mooncake Master 指标说明](../mooncake-master/mooncake_metrics.md#cache)。[读取与检查][W1777-1794] [异步读取][J1344-1372]

| 指标名 | 清单序号 | 类型与单位 | 统计口径与解读 | 源码与文档 |
|---|---:|---|---|---|
| `vllm:ascend_store_load_get_duration_seconds_bucket` | [41](./metrics-final.txt#L41) | histogram 桶 · 次 | 单次 worker 加载操作耗时不超过 `le` 秒的累计次数。该路径以秒计时，部分同步路径还包括读取前等待块清零的时间。 | [计时][W1777-1784] [汇总][A46-54] [上报][A109-134] |
| `vllm:ascend_store_load_get_duration_seconds_count` | [12](./metrics-final.txt#L12) | histogram 计数 · 次 | 已记录的加载调用次数。一个调用可处理多个 Key。 | [计时][W1777-1784] [汇总][A46-54] [上报][A109-134] |
| `vllm:ascend_store_load_get_duration_seconds_sum` | [25](./metrics-final.txt#L25) | histogram 总和 · s | 已记录调用的耗时之和。不同 worker 可并行执行，不能把总和当成请求的实际等待时间。 | [计时][W1777-1784] [汇总][A46-54] [上报][A109-134] |
| `vllm:ascend_store_load_get_duration_seconds_created` | [132](./metrics-final.txt#L132) | gauge · Unix 秒 | AscendStore 读取耗时直方图的创建时间戳。 | [导出][Y640-654] |
| `vllm:ascend_store_load_get_keys_total` | [3](./metrics-final.txt#L3) | counter · 个 Key | 每次读取返回后，按传入的 Key 列表长度累加。重复读取会重复计数，不能用它表示去重 Key 数或成功命中数。 | [调用][J1344-1368] [记录][A67-71] |
| `vllm:ascend_store_load_get_keys_created` | [122](./metrics-final.txt#L122) | gauge · Unix 秒 | AscendStore 读取 Key 数计数器的创建时间戳。 | [导出][Y280-317] |
| `vllm:ascend_store_delayed_release_requests` | [93](./metrics-final.txt#L93) | gauge · 请求 | 因异步保存尚未完成而暂时保留 KV 块的已结束请求数。 | [定义][A87-97] [更新][A135-142] |
| `vllm:ascend_store_delayed_release_blocks` | [32](./metrics-final.txt#L32) | gauge · 个块引用 | 上述请求仍持有的 KV 块引用数。多个请求可引用同一块，不能直接乘以块大小推算物理占用。 | [定义][A98-108] [更新][A135-142] |

**延迟释放的读数限制**　参考版本仅在上报数据包含相应字段时更新这两个 gauge。在该版本的 `vllm_ascend/` 目录中能找到 `set_delayed_release` 定义，未找到直接调用点。仅凭零值无法区分“没有积压”和“没有更新”。[赋值][A73-75] [上报][A135-142]

<a id="sampling"></a>

## 6. 采样参数与候选输出

当采样参数 `n` 大于 1 时，一次请求可产生多条候选输出。参考实现等最后一个子请求结束，再记录父请求的 `n` 和最长实际输出。若 `n=2`、`max_tokens=128`，两条输出长度分别为 30 和 50，则输出长度直方图记录 30 和 50，最长输出直方图只记录 50。[结束路径][O1069-1083] [父请求汇总][F145-167]

| 指标名 | 清单序号 | 类型与单位 | 统计口径与解读 | 源码与文档 |
|---|---:|---|---|---|
| `vllm:request_params_n_bucket` | [134](./metrics-final.txt#L134) | histogram 桶 · 请求 | 请求的候选输出数 `n` 不超过 `le` 的累计请求数。 | [汇总][F151-167] [采样][L1292-1297] |
| `vllm:request_params_n_count` | [37](./metrics-final.txt#L37) | histogram 计数 · 请求 | 已记录 `n` 的请求数，同一父请求只计一次。 | [汇总][F151-167] [采样][L1292-1297] |
| `vllm:request_params_n_sum` | [118](./metrics-final.txt#L118) | histogram 总和 · 条候选 | 各请求设置的 `n` 之和，表示请求的候选总数。 | [汇总][F151-167] [采样][L1292-1297] |
| `vllm:request_params_n_created` | [33](./metrics-final.txt#L33) | gauge · Unix 秒 | 采样参数 n 直方图的创建时间戳。 | [导出][Y640-654] |
| `vllm:request_params_max_tokens_bucket` | [153](./metrics-final.txt#L153) | histogram 桶 · 请求 | 记录的 `max_tokens` 参数不超过 `le` 个 token 的累计请求数。 | [参数][O1069-1078] [条件][L1341-1344] |
| `vllm:request_params_max_tokens_count` | [85](./metrics-final.txt#L85) | histogram 计数 · 请求 | 已结束且记录了该参数的请求数。参考实现仅在参数有值且非零时采样。 | [参数][O1069-1078] [条件][L1341-1344] |
| `vllm:request_params_max_tokens_sum` | [87](./metrics-final.txt#L87) | histogram 总和 · token | 各次记录的输出长度上限之和，不代表实际生成量。 | [参数][O1069-1078] [条件][L1341-1344] |
| `vllm:request_params_max_tokens_created` | [56](./metrics-final.txt#L56) | gauge · Unix 秒 | 输出长度上限直方图的创建时间戳。 | [导出][Y640-654] |
| `vllm:request_max_num_generation_tokens_bucket` | [148](./metrics-final.txt#L148) | histogram 桶 · 请求 | 最长候选输出不超过 `le` 个 token 的累计请求数。 | [汇总][F145-167] [采样][L1292-1297] |
| `vllm:request_max_num_generation_tokens_count` | [62](./metrics-final.txt#L62) | histogram 计数 · 请求 | 按父请求汇总后的样本数。单候选请求直接使用实际输出长度。 | [汇总][F145-167] [采样][L1292-1297] |
| `vllm:request_max_num_generation_tokens_sum` | [97](./metrics-final.txt#L97) | histogram 总和 · token | 对每个请求取最长候选的实际 token 数后累加。所有候选总量应查看 `vllm:request_generation_tokens_sum`。 | [汇总][F145-167] [采样][L1292-1297] |
| `vllm:request_max_num_generation_tokens_created` | [82](./metrics-final.txt#L82) | gauge · Unix 秒 | 最长实际输出直方图的创建时间戳。 | [导出][Y640-654] |

<a id="spec"></a>

## 7. 推测解码与工具调用

每轮推测解码可提出多个草稿 token。按轮计算的平均接受长度与按 token 计算的接受比例有不同的分母。清单没有按位置统计的验证次数，单凭各位置接受量不能得到该位置的条件接受率。[草稿记录][D45-61] [位置上报][D307-342]

| 指标名 | 清单序号 | 类型与单位 | 统计口径与解读 | 源码与文档 |
|---|---:|---|---|---|
| `vllm:spec_decode_num_drafts_total` | [79](./metrics-final.txt#L79) | counter · 轮 | 累计记录的草稿轮次。每次记录一组草稿加一，与组内 token 个数无关。 | [记录][D45-54] [上报][D307-318] |
| `vllm:spec_decode_num_drafts_created` | [45](./metrics-final.txt#L45) | gauge · Unix 秒 | 草稿轮次计数器的创建时间戳。 | [导出][Y280-317] |
| `vllm:spec_decode_num_draft_tokens_total` | [100](./metrics-final.txt#L100) | counter · token | 累计提出的草稿 token 数。其增量除以同期草稿轮次增量可得到平均每轮草稿长度。 | [记录][D45-61] [上报][D307-318] |
| `vllm:spec_decode_num_draft_tokens_created` | [130](./metrics-final.txt#L130) | gauge · Unix 秒 | 草稿 token 计数器的创建时间戳。 | [导出][Y280-317] |
| `vllm:spec_decode_num_accepted_tokens_total` | [54](./metrics-final.txt#L54) | counter · token | 累计接受的草稿 token 数，不含目标模型额外生成的 token。与同期草稿 token 总量比较可估算接受比例。 | [记录][D45-61] [上报][D307-318] |
| `vllm:spec_decode_num_accepted_tokens_created` | [57](./metrics-final.txt#L57) | gauge · Unix 秒 | 接受的草稿 token 计数器的创建时间戳。 | [导出][Y280-317] |
| `vllm:spec_decode_num_accepted_tokens_per_pos_total` | [106](./metrics-final.txt#L106) | counter · token | 按从 0 开始的 `position` 计数。例如本轮接受前 2 个草稿 token，位置 0 和 1 分别加一。 | [记录][D51-61] [标签][D327-342] |
| `vllm:spec_decode_num_accepted_tokens_per_pos_created` | [89](./metrics-final.txt#L89) | gauge · Unix 秒 | 分位置接受量计数器的创建时间戳。 | [导出][Y280-317] |
| `vllm:tool_call_parser_invocations_total` | [136](./metrics-final.txt#L136) | counter · 次 | 解析器的调用次数，按 `mode`、`outcome` 和 `request_type` 等区分。解析出工具调用后，工具未必实际执行。流式解析可多次计数。 | [定义][T15-55] [计数][T74-108] |
| `vllm:tool_call_parser_invocations_created` | [34](./metrics-final.txt#L34) | gauge · Unix 秒 | 工具调用解析计数器的创建时间戳。 | [导出][Y280-317] |

<a id="perf"></a>

## 8. 单卡计算量与访存估算

指标名沿用上游的 `per_gpu`。下表给出基于模型结构估算的工作量，不能直接当成设备性能计数器读数。在 NPU 部署上，应核对当前模型和后端是否提供相应统计，不能仅根据指标存在或为零判断硬件负载。[更新条件][P1800-1809]

| 指标名 | 清单序号 | 类型与单位 | 统计口径与解读 | 源码与文档 |
|---|---:|---|---|---|
| `vllm:estimated_flops_per_gpu_total` | [129](./metrics-final.txt#L129) | counter · FLOP | 单卡累计浮点运算次数估算值。取每秒增量才得到估算的 FLOP/s。 | [定义][P1764-1774] [累加][P1800-1809] |
| `vllm:estimated_flops_per_gpu_created` | [74](./metrics-final.txt#L74) | gauge · Unix 秒 | 单卡浮点运算量计数器的创建时间戳。 | [导出][Y280-317] |
| `vllm:estimated_read_bytes_per_gpu_total` | [72](./metrics-final.txt#L72) | counter · B | 估算单卡从设备内存读取的累计字节数。每秒增量表示估算读取带宽。 | [定义][P1776-1786] [累加][P1800-1809] |
| `vllm:estimated_read_bytes_per_gpu_created` | [107](./metrics-final.txt#L107) | gauge · Unix 秒 | 单卡读取量计数器的创建时间戳。 | [导出][Y280-317] |
| `vllm:estimated_write_bytes_per_gpu_total` | [116](./metrics-final.txt#L116) | counter · B | 估算单卡写入设备内存的累计字节数。该值不代表向外部 KV 存储发送的数据量。 | [定义][P1788-1798] [累加][P1800-1809] |
| `vllm:estimated_write_bytes_per_gpu_created` | [20](./metrics-final.txt#L20) | gauge · Unix 秒 | 单卡写入量计数器的创建时间戳。 | [导出][Y280-317] |

<a id="http"></a>

## 9. HTTP 请求、数据大小与延迟

参考版本的 vLLM 将 `/metrics`、`/health` 等路径排除在 HTTP 统计之外。下文按 FastAPI Instrumentator 的默认配置解释标签。`highr` 是原始指标名的一部分，指更细的延迟分桶。两套延迟直方图可能观察同一批请求，不应把它们的计数相加。[路由配置][V56-81] [默认设置][H616-673]

| 指标名 | 清单序号 | 类型与单位 | 统计口径与解读 | 源码与文档 |
|---|---:|---|---|---|
| `http_requests_total` | [101](./metrics-final.txt#L101) | counter · 次 | 累计进入中间件统计的 HTTP 请求数。按 `handler`、`method` 和 `status` 区分。HTTP 请求与引擎子请求可能不是一一对应。 | [定义][H708-721] [上报][H778-790] |
| `http_requests_created` | [143](./metrics-final.txt#L143) | gauge · Unix 秒 | HTTP 请求计数器的创建时间戳。 | [导出][Y280-317] |
| `http_request_size_bytes_count` | [21](./metrics-final.txt#L21) | summary 计数 · 次 | 按 `handler` 统计请求大小样本数。缺少 `Content-Length` 时也会以 0 计入一次。 | [定义][H722-748] [采样][H792-809] |
| `http_request_size_bytes_sum` | [35](./metrics-final.txt#L35) | summary 总和 · B | 请求头 `Content-Length` 的累计字节数。未声明长度的请求可能使总量偏低。 | [定义][H722-748] [采样][H792-809] |
| `http_request_size_bytes_created` | [66](./metrics-final.txt#L66) | gauge · Unix 秒 | HTTP 请求大小摘要的创建时间戳。 | [导出][Y514-523] |
| `http_response_size_bytes_count` | [91](./metrics-final.txt#L91) | summary 计数 · 次 | 按 `handler` 统计响应大小样本数。无响应头或缺少长度时记一次零值。 | [定义][H722-748] [采样][H792-809] |
| `http_response_size_bytes_sum` | [94](./metrics-final.txt#L94) | summary 总和 · B | 响应头 `Content-Length` 的累计字节数。流式响应可能缺少该头，无法据此准确推算网络流量。 | [定义][H722-748] [采样][H792-809] |
| `http_response_size_bytes_created` | [30](./metrics-final.txt#L30) | gauge · Unix 秒 | HTTP 响应大小摘要的创建时间戳。 | [导出][Y514-523] |
| `http_request_duration_seconds_bucket` | [59](./metrics-final.txt#L59) | histogram 桶 · 请求 | 各 `handler`、`method` 下，耗时不超过 `le` 秒的累计请求数。适合比较不同路由。 | [定义][H761-777] [计时][H778-820] |
| `http_request_duration_seconds_count` | [51](./metrics-final.txt#L51) | histogram 计数 · 请求 | 各路由和方法累计记录的请求耗时样本数。 | [定义][H761-777] [计时][H778-820] |
| `http_request_duration_seconds_sum` | [65](./metrics-final.txt#L65) | histogram 总和 · s | 各路由和方法累计记录的请求耗时。默认包含流式响应过程。 | [定义][H761-777] [计时][H778-820] |
| `http_request_duration_seconds_created` | [138](./metrics-final.txt#L138) | gauge · Unix 秒 | 分路由 HTTP 延迟直方图的创建时间戳。 | [导出][Y640-654] |
| `http_request_duration_highr_seconds_bucket` | [127](./metrics-final.txt#L127) | histogram 桶 · 请求 | 按更细的 `le` 桶累计耗时不超过上限的请求数，默认不带路由、方法和状态标签。 | [配置][H616-644] [定义][H749-759] [计时][H811-820] |
| `http_request_duration_highr_seconds_count` | [70](./metrics-final.txt#L70) | histogram 计数 · 请求 | 高分辨率直方图累计记录的请求数。默认不限于 2xx。 | [配置][H616-644] [定义][H749-759] [计时][H811-820] |
| `http_request_duration_highr_seconds_sum` | [39](./metrics-final.txt#L39) | histogram 总和 · s | 高分辨率直方图记录的请求耗时总和。适合查看整个目标的延迟。 | [配置][H616-644] [定义][H749-759] [计时][H811-820] |
| `http_request_duration_highr_seconds_created` | [121](./metrics-final.txt#L121) | gauge · Unix 秒 | 高分辨率 HTTP 延迟直方图的创建时间戳。 | [导出][Y640-654] |

<a id="runtime"></a>

## 10. 服务进程与 Python 运行时

这些指标描述导出端所观察的进程或解释器。参考进程采集器读取 Linux 的 `/proc`，不能将读数直接当成整台主机或全部 worker 的资源总量。

| 指标名 | 清单序号 | 类型与单位 | 统计口径与解读 | 源码与文档 |
|---|---:|---|---|---|
| `process_resident_memory_bytes` | [8](./metrics-final.txt#L8) | gauge · B | 进程当前常驻物理内存（RSS），包括驻留的共享页。多个进程的 RSS 直接相加可能重复计算共享内存。 | [进程][B60-78] |
| `process_virtual_memory_bytes` | [128](./metrics-final.txt#L128) | gauge · B | 进程当前虚拟地址空间大小。映射的地址范围可大于实际驻留内存。 | [进程][B60-78] |
| `process_cpu_seconds_total` | [92](./metrics-final.txt#L92) | counter · s | 进程累计消耗的用户态和内核态 CPU 秒数。每秒增加 1 个 CPU 秒约等于持续占用一个逻辑核，多线程时可超过 1。 | [进程][B69-78] |
| `process_start_time_seconds` | [40](./metrics-final.txt#L40) | gauge · Unix 秒 | 进程启动时间戳。用当前 Unix 时间减去该值可估算运行时长。进程启动和创建指标的时间可能不同。 | [进程][B69-78] |
| `process_open_fds` | [83](./metrics-final.txt#L83) | gauge · 个 | 进程当前打开的文件描述符数，含套接字等。持续增长时可对照同一进程的软上限。 | [进程][B80-94] |
| `process_max_fds` | [14](./metrics-final.txt#L14) | gauge · 个 | 进程可打开的文件描述符软上限，不能按主机所有进程的合计上限解读。 | [进程][B80-94] |
| `python_info` | [71](./metrics-final.txt#L71) | gauge · 标识 | 数值固定为 1。通过 `implementation` 和 `version` 等标签查看 Python 实现和版本。 | [平台][I17-44] |
| `python_gc_collections_total` | [18](./metrics-final.txt#L18) | counter · 轮 | 按 `generation`（代）累计垃圾回收轮次。单次回收可以处理多个对象，也可能没有回收对象。 | [回收][G17-40] |
| `python_gc_objects_collected_total` | [139](./metrics-final.txt#L139) | counter · 个对象 | 按垃圾回收代累计成功回收的对象数。不能用对象个数直接换算释放的内存字节数。 | [回收][G17-40] |
| `python_gc_objects_uncollectable_total` | [144](./metrics-final.txt#L144) | counter · 个对象 | 按垃圾回收代累计发现的不可回收对象数。当前仍存活的对象数需要另行测量。 | [回收][G17-40] |

<a id="scrape"></a>

## 11. Prometheus 抓取状态

以下 5 个指标由 Prometheus 在抓取时生成。直接请求 rank 的 `/metrics` 时，通常不会看到它们。排查缺失数据时，先在 Prometheus 里确认目标的 `job` 和 `instance`，再看 `up` 与本次样本量。[官方说明][jobs]

| 指标名 | 清单序号 | 类型与单位 | 统计口径与解读 | 源码与文档 |
|---|---:|---|---|---|
| `up` | [11](./metrics-final.txt#L11) | gauge · 状态位 | 这次抓取成功时为 1，失败时为 0。值为 1 只能说明指标抓取成功，推理请求是否正常还需查看服务指标。 | [抓取][jobs] |
| `scrape_duration_seconds` | [9](./metrics-final.txt#L9) | gauge · s | 本次抓取的耗时。接近抓取超时时间时应排查指标端点及采集链路。不能用来估计推理延迟。 | [抓取][jobs] |
| `scrape_samples_scraped` | [10](./metrics-final.txt#L10) | gauge · 个样本 | 本次从目标抓取的样本数。同一指标名下的不同标签组合分别计数。 | [抓取][jobs] |
| `scrape_samples_post_metric_relabeling` | [52](./metrics-final.txt#L52) | gauge · 个样本 | 执行指标重标记后保留的样本数。与同一次抓取的原始样本数相比，可检查过滤规则的影响。 | [抓取][jobs] |
| `scrape_series_added` | [31](./metrics-final.txt#L31) | gauge · 条序列 | 本次抓取大约新增的时间序列数。突增时检查目标重启和标签变化。该值为单次估计，不随抓取次数单调累加。 | [抓取][jobs] |

<a id="queries"></a>

## 常用 PromQL 查询

以下示例使用 5 分钟窗口，假定 `job` 和 `instance` 唯一定位一个抓取目标。实际查询时，请按部署标签筛选 P 或 D 实例。若一个目标包含多个引擎，可在聚合时保留 `engine`。计算比率时，分母为零的窗口没有有效结果。分位数必须保留 `le`，合并之前还应确认桶边界一致。[PromQL 函数][functions]

**各目标每秒生成的 token 数**

```promql
sum by (job, instance, model_name) (
  rate(vllm:generation_tokens_total[5m])
)
```

**各目标首 token 延迟的 P95（秒）**

```promql
histogram_quantile(
  0.95,
  sum by (job, instance, model_name, le) (
    rate(vllm:time_to_first_token_seconds_bucket[5m])
  )
)
```

**本地前缀缓存按 token 计算的命中率（百分比）**

```promql
100 * sum by (job, instance, model_name) (
  rate(vllm:prefix_cache_hits_total[5m])
)
/
sum by (job, instance, model_name) (
  rate(vllm:prefix_cache_queries_total[5m])
)
```

**AscendStore 每次读取的平均耗时（毫秒）**

```promql
1000 * sum by (job, instance, model_name) (
  rate(vllm:ascend_store_load_get_duration_seconds_sum[5m])
)
/
sum by (job, instance, model_name) (
  rate(vllm:ascend_store_load_get_duration_seconds_count[5m])
)
```

## 核对范围与资料

- 名称和序号以[原始清单](./metrics-final.txt)为准。表中逐行保留 153 个完整名称，包含经典直方图、摘要的各个后缀和创建时间序列。相同基础名称的多个后缀描述同一组统计，不能将它们算作多个独立的业务事件。
- [vLLM 生产指标文档][vllm]介绍通用含义。表中链接指向参考版本的指标定义、采样逻辑或导出逻辑。对于创建时间，可结合同组的计数器、直方图或摘要行查找对应业务实现。
- 这里按源码和指标清单解释统计口径。要核对线上读数，需要同一时间段内的实际样本、标签和抓取配置。

[A109-134]: https://github.com/vllm-project/vllm-ascend/blob/2a2dbede8683dbc70e1d64dc76d19d866e02ca90/vllm_ascend/distributed/kv_transfer/kv_pool/ascend_store/metrics.py#L109-L134
[A135-142]: https://github.com/vllm-project/vllm-ascend/blob/2a2dbede8683dbc70e1d64dc76d19d866e02ca90/vllm_ascend/distributed/kv_transfer/kv_pool/ascend_store/metrics.py#L135-L142
[A46-54]: https://github.com/vllm-project/vllm-ascend/blob/2a2dbede8683dbc70e1d64dc76d19d866e02ca90/vllm_ascend/distributed/kv_transfer/kv_pool/ascend_store/metrics.py#L46-L54
[A67-71]: https://github.com/vllm-project/vllm-ascend/blob/2a2dbede8683dbc70e1d64dc76d19d866e02ca90/vllm_ascend/distributed/kv_transfer/kv_pool/ascend_store/metrics.py#L67-L71
[A73-75]: https://github.com/vllm-project/vllm-ascend/blob/2a2dbede8683dbc70e1d64dc76d19d866e02ca90/vllm_ascend/distributed/kv_transfer/kv_pool/ascend_store/metrics.py#L73-L75
[A87-97]: https://github.com/vllm-project/vllm-ascend/blob/2a2dbede8683dbc70e1d64dc76d19d866e02ca90/vllm_ascend/distributed/kv_transfer/kv_pool/ascend_store/metrics.py#L87-L97
[A98-108]: https://github.com/vllm-project/vllm-ascend/blob/2a2dbede8683dbc70e1d64dc76d19d866e02ca90/vllm_ascend/distributed/kv_transfer/kv_pool/ascend_store/metrics.py#L98-L108
[B60-78]: https://github.com/prometheus/client_python/blob/v0.22.0/prometheus_client/process_collector.py#L60-L78
[B69-78]: https://github.com/prometheus/client_python/blob/v0.22.0/prometheus_client/process_collector.py#L69-L78
[B80-94]: https://github.com/prometheus/client_python/blob/v0.22.0/prometheus_client/process_collector.py#L80-L94
[C10-24]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/cache_hit_source.py#L10-L24
[D307-318]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/spec_decode/metrics.py#L307-L318
[D307-342]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/spec_decode/metrics.py#L307-L342
[D327-342]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/spec_decode/metrics.py#L327-L342
[D45-54]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/spec_decode/metrics.py#L45-L54
[D45-61]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/spec_decode/metrics.py#L45-L61
[D51-61]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/spec_decode/metrics.py#L51-L61
[F145-167]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/engine/parallel_sampling.py#L145-L167
[F151-167]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/engine/parallel_sampling.py#L151-L167
[G17-40]: https://github.com/prometheus/client_python/blob/v0.22.0/prometheus_client/gc_collector.py#L17-L40
[H616-644]: https://github.com/trallnag/prometheus-fastapi-instrumentator/blob/v8.0.2/src/prometheus_fastapi_instrumentator/metrics.py#L616-L644
[H616-673]: https://github.com/trallnag/prometheus-fastapi-instrumentator/blob/v8.0.2/src/prometheus_fastapi_instrumentator/metrics.py#L616-L673
[H708-721]: https://github.com/trallnag/prometheus-fastapi-instrumentator/blob/v8.0.2/src/prometheus_fastapi_instrumentator/metrics.py#L708-L721
[H722-748]: https://github.com/trallnag/prometheus-fastapi-instrumentator/blob/v8.0.2/src/prometheus_fastapi_instrumentator/metrics.py#L722-L748
[H749-759]: https://github.com/trallnag/prometheus-fastapi-instrumentator/blob/v8.0.2/src/prometheus_fastapi_instrumentator/metrics.py#L749-L759
[H761-777]: https://github.com/trallnag/prometheus-fastapi-instrumentator/blob/v8.0.2/src/prometheus_fastapi_instrumentator/metrics.py#L761-L777
[H778-790]: https://github.com/trallnag/prometheus-fastapi-instrumentator/blob/v8.0.2/src/prometheus_fastapi_instrumentator/metrics.py#L778-L790
[H778-820]: https://github.com/trallnag/prometheus-fastapi-instrumentator/blob/v8.0.2/src/prometheus_fastapi_instrumentator/metrics.py#L778-L820
[H792-809]: https://github.com/trallnag/prometheus-fastapi-instrumentator/blob/v8.0.2/src/prometheus_fastapi_instrumentator/metrics.py#L792-L809
[H811-820]: https://github.com/trallnag/prometheus-fastapi-instrumentator/blob/v8.0.2/src/prometheus_fastapi_instrumentator/metrics.py#L811-L820
[I17-44]: https://github.com/prometheus/client_python/blob/v0.22.0/prometheus_client/platform_collector.py#L17-L44
[J1344-1368]: https://github.com/vllm-project/vllm-ascend/blob/2a2dbede8683dbc70e1d64dc76d19d866e02ca90/vllm_ascend/distributed/kv_transfer/kv_pool/ascend_store/kv_transfer.py#L1344-L1368
[J1344-1372]: https://github.com/vllm-project/vllm-ascend/blob/2a2dbede8683dbc70e1d64dc76d19d866e02ca90/vllm_ascend/distributed/kv_transfer/kv_pool/ascend_store/kv_transfer.py#L1344-L1372
[K306-315]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/core/kv_cache_manager.py#L306-L315
[L1160-1164]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L1160-L1164
[L1161-1176]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L1161-L1176
[L1167-1177]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L1167-L1177
[L1178-1182]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L1178-L1182
[L1182-1207]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L1182-L1207
[L1184-1189]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L1184-L1189
[L1191-1207]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L1191-L1207
[L1196-1207]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L1196-L1207
[L1255-1257]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L1255-L1257
[L1276-1283]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L1276-L1283
[L1276-1284]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L1276-L1284
[L1276-1290]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L1276-L1290
[L1284-1290]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L1284-L1290
[L1287-1290]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L1287-L1290
[L1292-1297]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L1292-L1297
[L1298-1301]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L1298-L1301
[L1303-1309]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L1303-L1309
[L1303-1312]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L1303-L1312
[L1307-1315]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L1307-L1315
[L1312-1318]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L1312-L1318
[L1313-1321]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L1313-L1321
[L1316-1321]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L1316-L1321
[L1322-1324]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L1322-L1324
[L1325-1331]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L1325-L1331
[L1332-1337]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L1332-L1337
[L1338-1340]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L1338-L1340
[L1341-1344]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L1341-L1344
[L1346-1347]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L1346-L1347
[L1349-1366]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L1349-L1366
[L513-520]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L513-L520
[L540-550]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L540-L550
[L561-581]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L561-L581
[L585-605]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L585-L605
[L633-642]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L633-L642
[L823-833]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L823-L833
[L858-873]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L858-L873
[L901-909]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/loggers.py#L901-L909
[O1069-1078]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/engine/output_processor.py#L1069-L1078
[O1069-1083]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/engine/output_processor.py#L1069-L1083
[P1764-1774]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/perf.py#L1764-L1774
[P1776-1786]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/perf.py#L1776-L1786
[P1788-1798]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/perf.py#L1788-L1798
[P1800-1809]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/perf.py#L1800-L1809
[Q1368-1375]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/core/sched/scheduler.py#L1368-L1375
[Q1704-1717]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/core/sched/scheduler.py#L1704-L1717
[Q2084-2093]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/core/sched/scheduler.py#L2084-L2093
[R77-98]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/engine/__init__.py#L77-L98
[S139-170]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/stats.py#L139-L170
[S174-186]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/stats.py#L174-L186
[S456-501]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/stats.py#L456-L501
[S483-490]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/stats.py#L483-L490
[S529-532]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/stats.py#L529-L532
[S534-556]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/stats.py#L534-L556
[S538-591]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/stats.py#L538-L591
[S547-558]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/stats.py#L547-L558
[S584-591]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/stats.py#L584-L591
[S605-615]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/stats.py#L605-L615
[S617-629]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/stats.py#L617-L629
[S625-633]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/stats.py#L625-L633
[S625-648]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/stats.py#L625-L648
[S628-636]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/stats.py#L628-L636
[S631-641]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/stats.py#L631-L641
[S635-648]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/stats.py#L635-L648
[S643-648]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/stats.py#L643-L648
[S649-665]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/v1/metrics/stats.py#L649-L665
[T15-55]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/parser/metrics.py#L15-L55
[T74-108]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/parser/metrics.py#L74-L108
[V56-81]: https://github.com/vllm-project/vllm/blob/5ad6aec7fc14c6af16302c1d8d749b30af0561f8/vllm/entrypoints/serve/instrumentator/metrics.py#L56-L81
[W1777-1784]: https://github.com/vllm-project/vllm-ascend/blob/2a2dbede8683dbc70e1d64dc76d19d866e02ca90/vllm_ascend/distributed/kv_transfer/kv_pool/ascend_store/pool_worker.py#L1777-L1784
[W1777-1794]: https://github.com/vllm-project/vllm-ascend/blob/2a2dbede8683dbc70e1d64dc76d19d866e02ca90/vllm_ascend/distributed/kv_transfer/kv_pool/ascend_store/pool_worker.py#L1777-L1794
[Y280-317]: https://github.com/prometheus/client_python/blob/v0.22.0/prometheus_client/metrics.py#L280-L317
[Y514-523]: https://github.com/prometheus/client_python/blob/v0.22.0/prometheus_client/metrics.py#L514-L523
[Y640-654]: https://github.com/prometheus/client_python/blob/v0.22.0/prometheus_client/metrics.py#L640-L654
[created]: https://prometheus.github.io/client_python/instrumenting/
[functions]: https://prometheus.io/docs/prometheus/latest/querying/functions/
[hist]: https://prometheus.github.io/client_python/instrumenting/histogram/
[jobs]: https://prometheus.io/docs/concepts/jobs_instances/
[summary]: https://prometheus.github.io/client_python/instrumenting/summary/
[types]: https://prometheus.io/docs/concepts/metric_types/
[vllm]: https://docs.vllm.ai/en/latest/usage/metrics/
