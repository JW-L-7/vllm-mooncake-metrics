# Mooncake Store Master 指标说明

**采集对象**　`GET http://localhost:9003/metrics` · [原始快照](./metrics.txt) · 136 个指标名（114 个 counter、22 个 gauge），按名称和标签去重后共 262 条时间序列。

**版本依据**　`mooncake_build_info` 报告 `display_version="0.3.13 (git: 78566d45)"`。下文按 [Mooncake 提交 78566d45](https://github.com/kvcache-ai/Mooncake/tree/78566d459c140956fd15606e102132b1acc83eec) 核对，`version="2.0.0"` 用于 Store RPC 兼容性判断。文中的默认参数和代码分支只描述这一提交，快照未提供运行时配置。[版本定义][V7-19] [官方监控文档][obs]

## 先看这份快照

| 观察项 | 快照读数 | 可以得出的结论 |
|---|---|---|
| 内存池 | 64 个不同的 `segment`，每段 70 GiB，共 **4,480 GiB（4.375 TiB）** | 64 段的容量之和与 Master 总容量 4,810,363,371,520 B 一致。每段已分配值均为 0，池内存使用率为 **0%**。 |
| 对象与查询 | Key 数、内存和文件缓存对象数、`total_get_nums_` 均为 0 | 采样时 Master 没有计入对象。查询分母为 0，**无法计算命中率**，也无法据此判断 vLLM 的前缀缓存效果。 |
| 客户端与后台活动 | 活跃客户端 64，挂载和重挂载各 64 次，Ping 和 FetchTasks 各 45,163 次 | Master 收到过心跳和任务轮询。空轮询也计数，这些请求量不能当成 KV 读写量。客户端、段和物理节点是不同的统计单位。 |
| 原文重复 | 第 400–402 行和 403–405 行均为 `master_batch_put_end_items_total`，值均为 0 | 同名同标签只列一次，不相加。对应版本的[导出代码][M1940-1946]只列出一次，单凭文件无法判断重复来源。[Prometheus 格式规范][prom]要求名称与标签组合唯一。 |

**查阅顺序**　[容量与对象](#capacity) · [读写与删除](#rw) · [挂载与心跳](#clients) · [复制与迁移](#replica) · [任务](#tasks) · [批量调用](#batch) · [缓存复用](#cache) · [驱逐与暂存](#eviction) · [SSD 回迁](#promotion) · [版本与高可用](#ha)

### 如何读表

- **gauge** 表示采样时的数值或状态。**counter** 累计事件或字节，可随进程重启而重置。单次采样无法计算每秒速率。官方摘要日志中的速率或窗口差值与这里的累计值口径不同。[监控说明][obs] [Prometheus 类型][types]
- **请求、对象和副本分别计数**。一个 RPC 可携带多个 Key，一个 Key 可有多个副本。普通 RPC 进入处理前计一次请求，返回错误时才记一次失败。网络中断等没有到达 Master 的请求不在该计数中。[RPC 计数封装][W39-58]
- **快照值**沿用原始单位，千位逗号仅方便阅读。相同指标的 `segment` 标签按名称合并展示，每个原始标签值仍可在 [metrics.txt](./metrics.txt) 中查到。各行末列的链接分别指向调用入口、具体处理逻辑或计数器实现。各节引用的官方文档介绍操作语义，计数细节以这次构建的实际更新路径为准。

<a id="capacity"></a>

## 1. 容量、对象与客户端

Master 在生成响应时[刷新存储快照][A547-554]，把内存与 NoF 的分配器快照[写入全局和分段指标][M761-799]。如果当前进程没有可用的服务实例，刷新逻辑会传入空快照。排查异常归零时，应同时核对 `/health` 的角色和服务就绪状态。[HTTP 接口][obs] [存储分层][layers] [软固定与超时][ttl] [NoF 部署][nof]

| 指标名 | 类型与单位 | 快照值 | 统计口径与解读 | 源码依据 |
|---|---|---:|---|---|
| `master_allocated_bytes` | gauge · B | 0 | 内存池各分配器的已用字节之和，共享同一个分配器时只算一次。写入预留和多个内存副本都可能占空间，不能用它表示 Master 进程的常驻内存或 NPU 显存。 | [分段][G99-144] [计数][M761-799] |
| `master_total_capacity_bytes` | gauge · B | 4,810,363,371,520 | 对挂载内存段及共享 CXL 分配器的容量求和，同一分配器只算一次。计算池占用率时以此为分母，容量为 0 时先检查挂载和服务状态。 | [分段][G99-144] [处理][S801-805] |
| `segment_allocated_bytes` | gauge · B | 每段 0 | 按分配器的非空段名聚合已用字节。比较相同 `segment` 下已用量与容量，可找出个别接近满载的段。全局值已包含这些分配。 | [分段][G99-118] [计数][M771-790] |
| `segment_total_capacity_bytes` | gauge · B | 每段 75,161,927,680 | 按 `segment` 汇总容量。同名分配器贡献相加，已消失的段标签会在刷新时移除。一个主机可有多个标签。 | [分段][G99-118] [计数][M771-790] |
| `master_nof_allocated_bytes` | gauge · B | 0 | 已挂载 NVMe-oF（NoF）SSD 池的分配器用量。NoF 副本占用单独核算，不能据此判断本地 SSD 卸载量。 | [分段][G1392-1402] [分段][G99-118] |
| `master_total_nof_capacity_bytes` | gauge · B | 0 | 已挂载 NoF 分配器可管理的容量总和。这里分母为 0，只能说快照没有报告可用的 NoF 池容量，不能推断机器有无 SSD。 | [分段][G1392-1402] [计数][M793-799] |
| `master_allocated_file_size_bytes` | gauge · B | 0 | 构造 `DISK` 或 `LOCAL_DISK` 副本时加上对象大小，销毁时扣减。按副本的逻辑大小累计，文件系统块对齐、剩余空间等需另查。 | [增加][D708-734] [扣减][D289-299] |
| `master_total_file_capacity_bytes` | gauge · B | 0 | 汇总有限的全局文件容量和客户端上报的本地 SSD 容量。全局容量配置为无限时只设标记，原始指标可为 0，不能把它读成磁盘已满。 | [配置][S523-532] [上报][S7604-7629] [计数][M818-855] |
| `master_key_count` | gauge · 个对象 | 0 | 按 `ObjectMetadata` 的构造和销毁增减。同一对象有多个副本仍只算一份元数据，尚在写入的对象也可能已计入，不能据此判断可读数量。 | [结构][H1075-1110] [处理][S3766-3788] |
| `master_soft_pin_key_count` | gauge · 个对象 | 0 | 记录已设置软固定（Soft Pin）期限的对象，随设置、解除、过期清理或对象销毁变化。清理可有延迟，且配置允许在压力下驱逐软固定对象。 | [结构][H1075-1110] [处理][S2599-2691] [处理][S10526-10534] |
| `master_active_clients` | gauge · 个客户端 | 64 | 客户端首次成功完成重挂载并进入 `ok_client_` 时加一，超时移出时减一。重复重挂载可幂等返回，不能按 Ping 次数或 TCP 连接数换算。 | [去重][S1042-1047] [加入][S1303-1306] [移出][S11415-11421] |

<a id="rw"></a>

## 2. 查存在、写入、定位副本与删除

[Store 设计文档][store]说明了写入的两个阶段。客户端先向 Master 请求空间，再传输数据并提交，放弃时可撤销。单条 [Upsert][R622-689] 与 Put 共用三组 RPC 计数。分配失败与副本不足在更深一层的 [分配函数][S4224-4248] 记录，单条写入、[批量写入][R466-497]和[需要新空间的 Upsert][S5363-5372] 都可能触发。

| 指标名 | 类型与单位 | 快照值 | 统计口径与解读 | 源码依据 |
|---|---|---:|---|---|
| `master_exist_key_requests_total` | counter · 次 | 0 | 检查单个 Key 是否有可读副本。不存在或暂无可读副本时正常返回 `false`，查到时授予读租约。 | [RPC][R101-117] [处理][S2970-2989] |
| `master_exist_key_failures_total` | counter · 次 | 0 | 仅统计调用返回错误的次数，例如租户标识解析失败。用请求数减去失败数会把返回 `false` 的查询也算进去，无法得到命中数。 | [RPC][R44-52] [RPC][R101-117] [封装][W49-54] |
| `master_put_start_requests_total` | counter · 次 | 0 | 发起单对象 Put 或 Upsert，请求创建写入状态、申请或复用副本空间。一次调用可能产生多个目标副本，尚未确认数据写完。 | [RPC][R364-385] [更新][R622-643] [处理][S4495-4517] |
| `master_put_start_failures_total` | counter · 次 | 0 | 开始阶段返回错误的次数。普通 Put 遇到已有对象、参数无效或配额不足都可能失败，不能全归因于内存用尽。 | [RPC][R364-385] [处理][S4625-4686] |
| `master_put_start_alloc_failures_total` | counter · 次 | 0 | 申请内存或 NoF 副本失败，或分配结果无法满足当前写入模式的要求时累计。批内多个 Key 可分别触发，参数错误等在其他分支返回，勿用单条 PutStart 请求数直接作分母。 | [处理][S4297-4383] [RPC][R466-497] |
| `master_put_start_partial_allocations_total` | counter · 次 | 0 | 分配结果已通过写入策略检查，但实际内存或 NoF 副本少于要求时，每个对象加一。提示冗余度降低，后续仍需提交。 | [处理][S4359-4397] |
| `master_put_end_requests_total` | counter · 次 | 0 | 客户端通知 Master 完成写入，Master 核对写入者并将目标副本标为完成。重复提交已完成副本也会计一次请求。 | [RPC][R387-409] [处理][S4689-4765] |
| `master_put_end_failures_total` | counter · 次 | 0 | 提交返回错误，如对象已消失、写入者不符或当前没有可提交的写入。应检查开始与提交之间的状态变化。 | [RPC][R387-409] [处理][S4689-4765] |
| `master_put_revoke_requests_total` | counter · 次 | 0 | 请求撤销指定写入中仍处于处理状态的副本，清理预留。撤销成功也会增加该值，不能直接把它计为撤销失败。 | [RPC][R411-432] [处理][S4959-5010] |
| `master_put_revoke_failures_total` | counter · 次 | 0 | 撤销被拒绝，例如请求来自其他客户端、对象已消失或目标副本状态已不允许回滚。 | [RPC][R411-432] [处理][S4959-5010] |
| `master_get_replica_list_requests_total` | counter · 次 | 0 | 请求单个 Key 的可读副本位置。成功时返回描述符并刷新读租约，客户端后续的数据传输另行发生。 | [RPC][R262-282] [处理][S3847-3907] |
| `master_get_replica_list_failures_total` | counter · 次 | 0 | 包括对象不存在、全部副本已移除或暂未就绪。即使网络正常，查询未命中的 Key 也能使此项增加。 | [RPC][R262-282] [处理][S3847-3907] |
| `master_get_replica_list_by_regex_requests_total` | counter · 次 | 0 | 按正则表达式搜索 Key 并返回可读副本映射。一次扫描匹配多个对象也只加一，未找到可读对象时可返回空映射。 | [RPC][R236-261] [处理][S3795-3845] |
| `master_get_replica_list_by_regex_failures_total` | counter · 次 | 0 | 正则编译失败等导致整个调用返回错误时增加。仅跳过无可读副本的匹配项，不会使整个查询失败。 | [RPC][R236-261] [处理][S3795-3845] |
| `master_remove_requests_total` | counter · 个 Key | 0 | 单条 Remove 加一，BatchRemove 加输入 Key 数。反映尝试删除的对象数，不能直接换算成 RPC 次数。 | [RPC][R828-846] [批删][R896-922] |
| `master_remove_failures_total` | counter · 个 Key | 0 | 单删失败加一，批删按失败 Key 数累计。对象不存在、非强制删除遇到有效租约、复制任务进行中等都可触发。 | [批删][R896-922] [处理][S6590-6621] |
| `master_remove_by_regex_requests_total` | counter · 次 | 0 | 按正则表达式请求删除，按调用计数。即使匹配很多 Key，受租约保护或副本未完成的对象也可能被跳过。 | [RPC][R848-866] [处理][S6653-6702] |
| `master_remove_by_regex_failures_total` | counter · 次 | 0 | 只记录调用级错误，如非法正则。返回删除数量为 0 或跳过部分匹配对象都可能是正常返回。 | [RPC][R848-866] [处理][S6653-6702] |
| `master_remove_all_requests_total` | counter · 次 | 0 | 每次 RemoveAll 加一。空租户参数表示全租户，指定租户则仅清理该范围。删除多少对象不影响增量。 | [RPC][R868-894] |
| `master_remove_all_failures_total` | counter · 次 | 0 | **本版未见更新调用。** 接口直接返回删除数量，非法租户也可记录警告后返回 0，不能用此指标证明全部清理成功。 | [RPC][R868-894] [计数][M1000-1005] [初值][M548-561] |

<a id="clients"></a>

## 3. 内存段挂载与客户端心跳

客户端可以先注册段，再按心跳返回的 `NEED_REMOUNT` 重新提交自己的段列表。[客户端处理流程][C4973-4986]解释了为何两类请求可以同时出现。当前容量以第 1 节的分配器快照为准。

| 指标名 | 类型与单位 | 快照值 | 统计口径与解读 | 源码依据 |
|---|---|---:|---|---|
| `master_mount_segment_requests_total` | counter · 次 | 64 | 客户端向 Master 注册一个内存段。重复挂载已存在的段可幂等成功，所以累计挂载数不一定等于当前段数。 | [RPC][R925-937] [处理][S905-963] |
| `master_mount_segment_failures_total` | counter · 次 | 0 | 挂载返回错误时加一，例如心跳队列满或段管理器拒绝挂载。重复挂载返回的 `SEGMENT_ALREADY_EXISTS` 在此处被特殊处理。 | [RPC][R925-937] [处理][S905-963] |
| `master_unmount_segment_requests_total` | counter · 次 | 0 | 普通卸载和带宽限期的优雅卸载共用此项。优雅卸载请求成功可仅表示已安排后续移除，容量未必立即下降。 | [RPC][R988-1022] [处理][S2882-2918] |
| `master_unmount_segment_failures_total` | counter · 次 | 0 | 记录卸载操作被拒绝的次数，例如优雅卸载时段不属于该客户端。普通卸载在准备阶段发现段已不存在可幂等成功。 | [RPC][R988-1022] [普通][S2832-2840] [优雅][S2889-2905] |
| `master_remount_segment_requests_total` | counter · 次 | 64 | 客户端提交段列表以恢复注册关系，不论列表含几个段，每次调用都加一。已完成重挂载的客户端再次调用也会计数。 | [RPC][R958-969] [处理][S1015-1047] |
| `master_remount_segment_failures_total` | counter · 次 | 0 | 重挂载过程中校验或恢复失败的请求数。一次请求携带多个段，失败一次无法据此确定有几个段异常。 | [RPC][R958-969] [处理][S1027-1040] [回滚][S1062-1088] |
| `master_ping_requests_total` | counter · 次 | 45,163 | Master 收到一次 Ping 便加一。响应可为正常或要求重新挂载。客户端据此维护与 Master 的注册关系。 | [RPC][R1448-1459] [处理][S7424-7444] |
| `master_ping_failures_total` | counter · 次 | 0 | **本版未见更新调用。** Ping 处理只增加请求数。即使队列满返回错误，这条路径也没有递增失败数。排查时结合客户端日志和活跃客户端变化。 | [RPC][R1448-1459] [处理][S7436-7443] [计数][M1042-1047] [初值][M548-561] |

<a id="replica"></a>

## 4. 副本复制、迁移与磁盘回收

复制保留源副本，迁移在成功后移除源副本。两者均分准备、提交和撤销阶段。表中的 Copy 也包含 [DynamicReplicaCopy 系列调用][R1061-1209]。这些 RPC 只反映 Master 处理过的阶段请求，实际移动的数据量需从数据传输侧观察。

| 指标名 | 类型与单位 | 快照值 | 统计口径与解读 | 源码依据 |
|---|---|---:|---|---|
| `master_copy_start_requests_total` | counter · 次 | 0 | 请求从一个源段向一个或多个目标段复制对象。Master 跳过已有副本的目标，为新目标申请空间，按整个请求加一。 | [RPC][R1061-1113] [处理][S5896-5934] |
| `master_copy_start_failures_total` | counter · 次 | 0 | 目标段未挂载、源副本不存在、已有复制任务或目标分配失败等导致准备失败。一条请求有多个目标仍只记一次失败。 | [RPC][R1061-1113] [处理][S5778-5874] [分配][S5905-5922] |
| `master_copy_end_requests_total` | counter · 次 | 0 | 通知 Master 提交复制结果，确认目标副本完成并保留源副本。一个请求可涉及多个目标，不能按请求数计算新增副本数。 | [RPC][R1115-1161] [处理][S5969-6085] |
| `master_copy_end_failures_total` | counter · 次 | 0 | 提交时找不到对应任务、发起者不符、动态复制令牌失效或副本已丢失等导致返回错误。 | [RPC][R1115-1161] [处理][S5969-6085] |
| `master_copy_revoke_requests_total` | counter · 次 | 0 | 请求取消复制，解除源副本引用并清理为本次任务创建的目标。按撤销请求计数，与目标数量无关。 | [RPC][R1163-1209] [处理][S6144-6216] |
| `master_copy_revoke_failures_total` | counter · 次 | 0 | Master 无法对上复制任务、客户端身份或动态复制版本时可拒绝撤销。该值描述清理操作自身的错误。 | [RPC][R1163-1209] [处理][S6144-6216] |
| `master_move_start_requests_total` | counter · 次 | 0 | 请求将对象从指定源段迁往目标段。Master 校验源和目标并登记迁移任务，尚未移除源副本。 | [RPC][R1211-1233] [处理][S6217-6264] |
| `master_move_start_failures_total` | counter · 次 | 0 | 源段与目标段相同、目标不可分配、没有源副本或已有并发复制任务等都会阻止迁移启动。 | [RPC][R1211-1233] [处理][S6217-6264] |
| `master_move_end_requests_total` | counter · 次 | 0 | 提交迁移结果，Master 确认目标后移除源副本。源缓冲区可能进入延迟释放队列，因此提交和空间回收可发生在不同时刻。 | [RPC][R1235-1256] [处理][S6444-6528] |
| `master_move_end_failures_total` | counter · 次 | 0 | 例如提交时源副本已失效、任务类型不符或客户端与发起者不符。出现错误时不能认为目标已接替源副本。 | [RPC][R1235-1256] [处理][S6343-6429] |
| `master_move_revoke_requests_total` | counter · 次 | 0 | 撤销未完成的迁移，释放源引用、删除本次新建的目标副本并清理任务。源副本仍存在时可继续保留。 | [RPC][R1258-1279] [处理][S6531-6588] |
| `master_move_revoke_failures_total` | counter · 次 | 0 | 找不到对象或进行中的迁移、客户端不符、任务实际为复制等都会使撤销返回错误。 | [RPC][R1258-1279] [处理][S6531-6588] |
| `master_evict_disk_replica_requests_total` | counter · 次 | 0 | 请求 Master 移除 `DISK` 或指定客户端的 `LOCAL_DISK` 副本记录。单个和批量接口每次均只加一，不能推算磁盘文件删除数量。 | [RPC][R1281-1341] [处理][S5651-5684] |
| `master_evict_disk_replica_failures_total` | counter · 次 | 0 | 单个调用返回错误或批内至少一项出错时加一。多个失败 Key 只贡献一次批请求失败，与第 6 节的整批失败口径不同。 | [RPC][R1328-1340] [处理][S5656-5673] |

<a id="tasks"></a>

## 5. 异步任务

[官方任务说明][tasks]中的创建、拉取、查询和完成上报是不同调用。例如客户端会[定期轮询][C4736-4768]，空结果也算一次成功调用。将一次任务的各阶段请求相加，会重复计算同一项工作。

| 指标名 | 类型与单位 | 快照值 | 统计口径与解读 | 源码依据 |
|---|---|---:|---|---|
| `master_create_copy_task_requests_total` | counter · 次 | 0 | 请求为一个 Key 创建异步复制任务。Master 从已有源中选取执行客户端，将目标段列表一起提交。任务成功入队后仍需实际执行。 | [RPC][R1346-1368] [处理][S12414-12474] |
| `master_create_copy_task_failures_total` | counter · 次 | 0 | 目标列表为空、目标不可分配、对象不存在或无法找到源客户端等导致提交失败。任务启动后的传输失败在这里看不到。 | [RPC][R1346-1368] [处理][S12414-12474] |
| `master_create_move_task_requests_total` | counter · 次 | 0 | 请求创建从指定源段到目标段的迁移任务，由源段对应的客户端执行。成功返回任务 ID，进度需另查。 | [RPC][R1370-1391] [处理][S12476-12536] |
| `master_create_move_task_failures_total` | counter · 次 | 0 | 源和目标相同、目标未挂载、源段没有该对象或任务提交出错等导致创建请求失败。 | [RPC][R1370-1391] [处理][S12476-12536] |
| `master_update_task_requests_total` | counter · 次 | 0 | 对应 `MarkTaskToComplete`，客户端提交任务 ID、最终状态和消息。上报任务执行失败也可以是一次成功的状态更新。 | [RPC][R1415-1425] [任务][T113-156] |
| `master_update_task_failures_total` | counter · 次 | 0 | 更新本身被拒绝才加一，如提交了非终态、任务 ID 不存在或上报者与任务的执行者不符。已结束任务的重复上报可返回成功。 | [RPC][R1415-1425] [任务][T113-156] |
| `master_query_task_requests_total` | counter · 次 | 0 | 按任务 ID 查询状态。对同一任务反复查询会多次累加，不能用作任务总数。 | [RPC][R1393-1400] [处理][S12538-12547] |
| `master_query_task_failures_total` | counter · 次 | 0 | 查不到任务 ID 时返回 `TASK_NOT_FOUND` 并加一。若查到的任务状态是失败，查询本身依然成功。 | [RPC][R1393-1400] [处理][S12538-12547] |
| `master_fetch_tasks_requests_total` | counter · 次 | 45,163 | 客户端每次拉取一批待执行任务加一，返回零个或多个任务都只加一。本次 45,163 次是轮询量。 | [RPC][R1402-1413] [处理][S12549-12559] [客户端][C4736-4758] |
| `master_fetch_tasks_failures_total` | counter · 次 | 0 | 仅在拉取处理返回错误时增加。本版 `FetchTasks` 将队列结果直接封装成列表返回，空队列正常，客户端超时也不能从这里直接读出。 | [RPC][R1402-1413] [处理][S12549-12559] [客户端][C4736-4758] |

<a id="batch"></a>

## 6. 批量调用

[官方批量指标说明][batchDoc]区分请求和单项结果。[计数器实现][M1072-1164]把每批调用计入 `requests_total`，输入长度计入 `items_total`。对非空批次，全失败和部分成功互斥，二者的失败项都进入 `failed_items_total`。各入口直接比较失败数和输入长度，空批次若到达该判断，也会因 `0 == 0` 进入全失败分支。

**示例**　一次 BatchGetReplicaList 查询 10 个 Key，8 个返回可读副本，2 个缺失。请求数增加 1，整批失败数增加 0，部分成功数增加 1，输入项增加 10，失败项增加 2。若改用 BatchExistKey，且缺失的 2 个 Key 正常返回 `false`，这 10 项均为成功返回。

### 6.1 批量检查 Key 是否可读

| 指标名 | 类型与单位 | 快照值 | 统计口径与解读 | 源码依据 |
|---|---|---:|---|---|
| `master_batch_exist_key_requests_total` | counter · 批 | 0 | 收到一次 BatchExistKey 加一。批内 Key 即使全部不存在，只要能返回布尔值，查询仍可全部成功。 | [RPC][R119-155] [处理][S3015-3049] |
| `master_batch_exist_key_failures_total` | counter · 批 | 0 | 每一项都返回错误才算整批失败，如租户参数解析失败导致全批返回错误。全部返回 `false` 不满足此条件。 | [RPC][R119-155] [处理][S3015-3049] |
| `master_batch_exist_key_partial_successes_total` | counter · 批 | 0 | 同批既出现错误又有布尔返回值时加一。只有 `true` 和 `false` 混合不会触发。 | [RPC][R119-155] [处理][S3015-3049] |
| `master_batch_exist_key_items_total` | counter · 个 Key | 0 | 按输入数组长度累计，包含重复 Key 和返回 `false` 的 Key。该值的增量除以同期批请求增量，可得到平均批大小。 | [RPC][R119-155] [处理][S3015-3049] |
| `master_batch_exist_key_failed_items_total` | counter · 个 Key | 0 | 按缺少有效返回值的条目累计。对象不存在或暂无可读副本会正常返回 `false`，不能用失败项统计缓存未命中。 | [RPC][R119-155] [处理][S3015-3049] |

### 6.2 批量查询客户端地址

| 指标名 | 类型与单位 | 快照值 | 统计口径与解读 | 源码依据 |
|---|---|---:|---|---|
| `master_batch_query_ip_requests_total` | counter · 批 | 0 | 按客户端 ID 列表查询段的传输端点，Master 提取并去重主机地址。无论返回多少地址，每次调用加一。 | [RPC][R157-195] [处理][S3481-3530] |
| `master_batch_query_ip_failures_total` | counter · 批 | 0 | 整体查询返回错误，或所有输入 ID 都未出现在结果映射中时加一，例如这些客户端均查不到对应段。 | [RPC][R157-195] [处理][S3481-3530] |
| `master_batch_query_ip_partial_successes_total` | counter · 批 | 0 | 部分输入 ID 能在返回映射中找到、部分缺失时加一。判据是 ID 是否存在，不检查每个 ID 对应几个地址。 | [RPC][R157-195] [处理][S3481-3530] |
| `master_batch_query_ip_items_total` | counter · 个 ID | 0 | 累加输入客户端 ID 的个数。重复 ID 仍占多个输入位置，一个 ID 对应多个地址仍只算一个输入项。 | [RPC][R157-195] [处理][S3481-3530] |
| `master_batch_query_ip_failed_items_total` | counter · 个 ID | 0 | 按输入位置检查 ID 是否缺失，缺失一个位置加一。映射里已有该 ID 但地址列表为空时，包装层不把它当缺项。 | [RPC][R157-195] [处理][S3481-3530] |

### 6.3 批量清理副本

| 指标名 | 类型与单位 | 快照值 | 统计口径与解读 | 源码依据 |
|---|---|---:|---|---|
| `master_batch_replica_clear_requests_total` | counter · 批 | 0 | 一次调用为指定客户端清理一组 Key 的副本。段名用于限定范围，空段名表示所有段。按调用计一次。 | [RPC][R197-234] [处理][S3532-3596] [指定段][S3642-3665] |
| `master_batch_replica_clear_failures_total` | counter · 批 | 0 | 整个调用返回错误或没有任何输入 Key 出现在清理结果里时加一。全部因租约未过期被跳过也可能触发。 | [RPC][R197-234] [处理][S3532-3596] [指定段][S3642-3665] |
| `master_batch_replica_clear_partial_successes_total` | counter · 批 | 0 | 返回的已清理 Key 数大于零、小于输入数时加一。可检查是否存在不属于请求客户端的对象或仍在使用的对象。 | [RPC][R197-234] [处理][S3532-3596] [指定段][S3642-3665] |
| `master_batch_replica_clear_items_total` | counter · 个 Key | 0 | 按请求中的 Key 数记账。一个 Key 对应多个副本时仍只占一个输入项，不能由此推算已释放的副本数。 | [RPC][R197-234] [处理][S3532-3596] [指定段][S3642-3665] |
| `master_batch_replica_clear_failed_items_total` | counter · 个 Key | 0 | 用输入 Key 数减去返回的已清理 Key 数。若调用整体出错则计全部。空 Key、对象不存在、所有者不符或租约有效等跳过项也会计入。 | [RPC][R197-234] [处理][S3532-3596] [指定段][S3642-3665] |

### 6.4 批量定位可读副本

| 指标名 | 类型与单位 | 快照值 | 统计口径与解读 | 源码依据 |
|---|---|---:|---|---|
| `master_batch_get_replica_list_requests_total` | counter · 批 | 0 | 客户端每次批量请求副本位置加一。同一批在缓存复用统计中还会按实际处理的 Key 分别计数。 | [RPC][R284-331] [处理][S4023-4084] |
| `master_batch_get_replica_list_failures_total` | counter · 批 | 0 | 批内所有项都返回错误时加一。全部 Key 缺失或暂时都没有可读副本，也能造成整批失败。 | [RPC][R284-331] [处理][S4023-4084] |
| `master_batch_get_replica_list_partial_successes_total` | counter · 批 | 0 | 同批至少有一个 Key 获得可读副本列表，同时至少有一个 Key 返回错误时加一。不能据此判断失败了多少个 Key。 | [RPC][R284-331] [处理][S4023-4084] |
| `master_batch_get_replica_list_items_total` | counter · 个 Key | 0 | 按输入 Key 数计入，和每个列表返回多少个副本无关。可以与 `failed_items_total` 的同期增量算出条目失败比例。 | [RPC][R284-331] [处理][S4023-4084] |
| `master_batch_get_replica_list_failed_items_total` | counter · 个 Key | 0 | 累计错误结果项，包含 `OBJECT_NOT_FOUND` 和 `REPLICA_IS_NOT_READY`。客户端取得位置后传输失败不在此处统计。 | [RPC][R284-331] [处理][S4023-4084] |

下面三组分别合并了批量 Put 和 [批量 Upsert][R691-824]。开始与撤销的输入是 Key 列表，提交的输入是对象元数据列表。

### 6.5 批量写入准备

| 指标名 | 类型与单位 | 快照值 | 统计口径与解读 | 源码依据 |
|---|---|---:|---|---|
| `master_batch_put_start_requests_total` | counter · 批 | 0 | 每批申请写入资源加一。一次调用可为多个 Key 各自分配副本或准备更新，计数发生在校验输入之前。 | [RPC][R435-532] [更新][R691-743] |
| `master_batch_put_start_failures_total` | counter · 批 | 0 | 全部条目返回错误的批数。Key 与长度数组、分组列表长度不一致时，整个批次可直接返回参数错误。 | [RPC][R435-532] [更新][R691-743] |
| `master_batch_put_start_partial_successes_total` | counter · 批 | 0 | 部分 Key 取得写入许可而其他 Key 返回错误时加一。单个 Key 只得到部分副本但策略允许成功，与本指标是两个概念。 | [RPC][R435-532] [更新][R691-743] |
| `master_batch_put_start_items_total` | counter · 个 Key | 0 | 累计提交的 Key 数，包含在参数校验阶段被拒绝的输入。无需等到数据写入或提交完成才计数。 | [RPC][R435-532] [更新][R691-743] |
| `master_batch_put_start_failed_items_total` | counter · 个 Key | 0 | 按 Key 累加开始阶段的错误，普通 Put 的已有对象冲突和分配不到句柄都包括在内，不能将其全部归为容量不足。 | [RPC][R435-532] [更新][R691-743] |

### 6.6 批量提交写入

| 指标名 | 类型与单位 | 快照值 | 统计口径与解读 | 源码依据 |
|---|---|---:|---|---|
| `master_batch_put_end_requests_total` | counter · 批 | 0 | 每批写入完成通知计一次。此时 Master 才逐项验证写入状态并尝试提交，未调用提交的写入不会贡献此值。 | [RPC][R536-573] [处理][S5095-5107] [更新][R749-787] |
| `master_batch_put_end_failures_total` | counter · 批 | 0 | 批内所有提交项都返回错误时加一，例如提交时所有对象均已不存在。需要结合开始阶段及提交时的错误排查。 | [RPC][R536-573] [处理][S5095-5107] [更新][R749-787] |
| `master_batch_put_end_partial_successes_total` | counter · 批 | 0 | 仅部分对象提交成功时加一。该批可同时包含已生效和被拒的对象，不能把整批视为同一个事务结果。 | [RPC][R536-573] [处理][S5095-5107] [更新][R749-787] |
| `master_batch_put_end_items_total` | counter · 项 | 0 | 累计输入的 `ObjectMeta` 条目数，每次调用加列表长度。原文件第 400–405 行重复，本表保留一个值。 | [RPC][R536-573] [处理][S5095-5107] [更新][R749-787] |
| `master_batch_put_end_failed_items_total` | counter · 项 | 0 | 按返回错误的提交条目累计，包括全失败批和部分成功批。写入方不匹配或没有待提交的写入都可能使条目失败。 | [RPC][R536-573] [处理][S5095-5107] [更新][R749-787] |

### 6.7 批量撤销写入

| 指标名 | 类型与单位 | 快照值 | 统计口径与解读 | 源码依据 |
|---|---|---:|---|---|
| `master_batch_put_revoke_requests_total` | counter · 批 | 0 | 每批撤销请求计一次。Master 对各 Key 分别处理未完成写入，一次请求可清理多个预留。 | [RPC][R576-617] [处理][S4959-4998] [更新][R789-824] |
| `master_batch_put_revoke_failures_total` | counter · 批 | 0 | 所有撤销项都返回错误时加一，例如整批都已没有可撤销的写入。原始写入失败本身不会自动增加该值。 | [RPC][R576-617] [处理][S4959-4998] [更新][R789-824] |
| `master_batch_put_revoke_partial_successes_total` | counter · 批 | 0 | 同一批中既有成功撤销也有拒绝撤销时加一，例如部分 Key 仍在写入、部分已经完成。 | [RPC][R576-617] [处理][S4959-4998] [更新][R789-824] |
| `master_batch_put_revoke_items_total` | counter · 个 Key | 0 | 按输入的撤销 Key 数累计，包括对象已消失或撤销请求不合法的项。并非实际释放的缓冲区数量。 | [RPC][R576-617] [处理][S4959-4998] [更新][R789-824] |
| `master_batch_put_revoke_failed_items_total` | counter · 个 Key | 0 | 累计撤销处理返回错误的 Key 数。可核对写入客户端身份、对象是否存在以及目标副本是否仍在处理中。 | [RPC][R576-617] [处理][S4959-4998] [更新][R789-824] |

<a id="cache"></a>

## 7. Store 观察到的缓存复用

**这里的“命中”发生在 Master 返回可读副本列表时**。Master 根据列表首项归类，客户端随后会按[本地性和介质类型选择副本][L2858-2875]，选择结果可能与首项不同。判定可读要求副本已完成、相关句柄有效且端点未被判失效。[可读性判断][S3766-3788] [统计口径说明][I660-669] [管理查询][adminRead]

例如，某 Key 同时有已完成的内存和本地磁盘副本，它在 `mem_cache_nums_` 和 `file_cache_nums_` 中各占一个名额。若一次查询返回的首项是内存副本，这次查询按内存命中计一次，文件层命中次数不变。

| 指标名 | 类型与单位 | 快照值 | 统计口径与解读 | 源码依据 |
|---|---|---:|---|---|
| `mem_cache_hit_nums_` | counter · 次 | 0 | 每个成功查询的 Key，若首个可读副本为 `MEMORY` 则加一。多份内存副本不重复计数，多次查询同一 Key 则分别计数。 | [单查][S3855-3906] [批查][S4023-4085] |
| `file_cache_hit_nums_` | counter · 次 | 0 | 首个可读副本为 `DISK` 或 `LOCAL_DISK` 时加一。可观察文件层参与定位的频度，不能据此断言客户端完成了一次物理 SSD 读。 | [单查][S3855-3906] [批查][S4023-4085] |
| `mem_cache_hit_bytes_total` | counter · B | 0 | 归为内存命中的每次查询加上对象元数据中的 `size`。按整个对象计算，即便客户端随后只取一部分或传输失败也不扣减。 | [单查][S3855-3906] [批查][S4023-4085] |
| `file_cache_hit_bytes_total` | counter · B | 0 | 归为文件命中的每次查询累加完整对象大小。用字节增量除以同期文件命中次数增量可估算平均命中对象大小，不能直接当作磁盘吞吐。 | [单查][S3855-3906] [批查][S4023-4085] |
| `mem_cache_nums_` | gauge · 个对象 | 0 | 对象首次具有已完成的内存副本时计入，最后一份完成的内存副本消失或对象移除时扣减。按对象去重，多副本不会成倍增加。 | [处理][S1772-1818] |
| `file_cache_nums_` | gauge · 个对象 | 0 | 只要有已完成的 `DISK` 或 `LOCAL_DISK` 副本就计入一次。与内存层可以重叠，两层相加可能大于 Key 数。 | [处理][S1772-1818] |
| `valid_get_nums_` | counter · 个 Key | 0 | 单条或批量查询中，每个得到非空可读副本列表的 Key 加一。首项若为其他介质也可计入，内存与文件命中次数之和未必等于它。 | [单查][S3855-3906] [批查][S4023-4085] |
| `total_get_nums_` | counter · 个 Key | 0 | 真正进入单条或批量 GetReplicaList 查找时逐 Key 加一，包含缺失和未就绪。ExistKey、正则扫描及管理端只读查询不走这两处计数。 | [单查][S3855-3906] [批查][S4023-4085] [管理][R334-362] |

**如何计算**　同一 Master、同一时间窗口内，且计数器未重置时，可用 `Δvalid_get_nums_ / Δtotal_get_nums_` 计算“查到可读副本的 Key 比例”。分母必须大于 0。它反映进入副本查询的 Key，不能换算为 vLLM 的请求或 Token 前缀命中率。把累计命中次数除以当前缓存对象数得到的是每个当前对象对应的历史命中次数，可大于 1。[源码中的计算与说明][M2010-2068]

<a id="eviction"></a>

## 8. 驱逐与延迟释放

[官方驱逐与超时说明][evictDoc]区分驱逐、放弃旧写入和回收空间。前四项由内存与 NoF 的驱逐流程共用，按[轮次、对象和字节][M1510-1518]分别计数。第 4 节的磁盘副本移除 RPC 单独计数。

| 指标名 | 类型与单位 | 快照值 | 统计口径与解读 | 源码依据 |
|---|---|---:|---|---|
| `master_successful_evictions_total` | counter · 轮 | 0 | 内存轮次只要驱逐了对象、清理了有内存占用的到期暂存项，或有对象因等待卸载而推迟驱逐，便可记成功。NoF 轮次要求驱逐对象数大于 0。成功轮数增加时回收字节可以为 0。 | [内存][S11099-11118] [NoF][S11345-11357] [暂存][S9731-9743] |
| `master_attempted_evictions_total` | counter · 轮 | 0 | 到达统计点的内存或 NoF 驱逐轮次各加一，包含成功和无进展的轮次。两个计数器的同期增量之差可反映未成功轮数。 | [计数][M1510-1518] [内存][S11110-11118] [NoF][S11345-11357] |
| `master_evicted_key_count` | counter · 个对象 | 0 | 按每轮实际记入驱逐结果的对象数累加，组驱逐按成员统计。某层移除了一个 Key 的副本，其他层仍可保留它，同一 Key 后续也可再次计入。 | [单项][S10536-10546] [对象组][S10584-10604] [NoF][S11323-11349] |
| `master_evicted_size_bytes` | counter · B | 0 | 按对象大小乘以移除的副本数累加。一次移除同一 Key 的两份副本可记两倍对象大小。该值反映驱逐记账量，不能当作同期池占用的净下降量。 | [内存][S10307-10340] [NoF][S11323-11349] [计数][M1510-1518] |
| `master_put_start_discard_cnt` | counter · 组 | 0 | 每创建一个 `DiscardedReplicas` 暂存组加一。一组可有多个副本。除同 Key 重新写入接替超时写入外，迁移后旧源副本也可进入该队列。 | [结构][H2831-2845] [超时][S4625-4654] [迁移][S6500-6521] |
| `master_put_start_release_cnt` | counter · 组 | 0 | 暂存组销毁时加一，例如清理器移除达到释放期限的组。与累计暂存组数相减可看有多少组尚未释放，无法直接表示回收了多少字节。 | [结构][H2846-2855] [处理][S9731-9743] [计数][M1167-1177] |
| `master_put_start_discarded_staging_size` | gauge · B | 0 | 当前所有暂存组中内存副本缓冲区大小之和，入组增加、销毁扣减。仅有其他介质的组不贡献内存字节，勿把它再加到池已分配量上。 | [结构][H2835-2852] [计数][M1167-1177] |

同 Key 旧写入没有完成副本且超过 `put_start_discard_timeout_sec` 时，新写入才有机会接替。旧缓冲区可继续暂存到原开始时间加 `put_start_release_timeout_sec`。两项默认分别为 30 秒和 600 秒，实际清理还取决于扫描时机。[参数说明][ttl] [接替路径][S4625-4654] [后台清理][S9452-9512]

<a id="promotion"></a>

## 9. 从本地 SSD 回迁到内存

这里的 `promotion` 指读到热对象后将其从 `LOCAL_DISK` 回迁到 DRAM。启用 `--promotion_on_hit` 后，查询发现有本地磁盘副本且没有内存副本时才会尝试入队。默认关闭，快照全零不足以判断实际开关。[官方部署参数][offload] [SSD 设计][ssd] [单次触发条件][S3909-3943] [批量触发条件][S4086-4129]

**流程**　读命中后依次检查频率、内存水位、对象状态及在途上限。入队后由持有磁盘副本的客户端执行，再向 Master 报告结果。暂时无法入队的对象可以进入候选集合，候选与已入队任务分开统计。

### 9.1 回迁任务及结果

| 指标名 | 类型与单位 | 快照值 | 统计口径与解读 | 源码依据 |
|---|---|---:|---|---|
| `master_promotion_in_flight` | gauge · 个任务 | 0 | 成功入队时增加，完成、执行失败、超时或取消时减少。包含排队和正在执行的任务，尚未获准入队的候选不占此数。 | [入队][S8971-8984] [结束][S9219-9229] [取消][H2214-2226] |
| `master_promotion_admitted_total` | counter · 次 | 0 | 任务成功推送给持有方并登记后加一。直接读命中与后台重试成功均可计入，已在途的同一 Key 再次被读不会重复建任务。 | [去重][S8884-8898] [入队][S8930-8984] |
| `master_promotion_completed_total` | counter · 个任务 | 0 | 收到成功通知后，Master 找到指定暂存内存副本并将其提交完成才加一。持有方报告成功但副本已失效时可改记取消。 | [处理][S9139-9164] [记账][S9219-9229] |
| `master_promotion_completed_bytes_total` | counter · B | 0 | 仅成功提交的任务按登记的本地磁盘对象大小累计。结合完成任务数的同期增量可算平均回迁对象大小，未提交的传输不计。 | [取值][S8930-8935] [记账][S9201-9227] |
| `master_promotion_expired_total` | counter · 个任务 | 0 | 清理线程发现当前阶段开始时间加 `put_start_release_timeout_sec` 已到期，移除任务并加一。成功分配目标缓冲区会重设起点，排队和传输分阶段计时。 | [起点][S9105-9117] [到期][S9682-9715] |
| `master_promotion_failed_total` | counter · 个任务 | 0 | 持有客户端通过 `NotifyPromotionFailure` 报告失败，Master 清理匹配任务后计入。仍有磁盘源的对象可能再次成为候选，同一 Key 可多次失败。 | [处理][S9256-9293] [重试][S9311-9326] |
| `master_promotion_cancelled_total` | counter · 个任务 | 0 | 对象或回迁所需副本被移除，或成功通知到达时已无法提交指定暂存副本，任务按取消收尾。它与客户端主动上报失败分开记录。 | [结构][H2214-2228] [处理][S7181-7209] [提交][S9220-9238] |

### 9.2 未通过入队检查

| 指标名 | 类型与单位 | 快照值 | 统计口径与解读 | 源码依据 |
|---|---|---:|---|---|
| `master_promotion_rejected_frequency_total` | counter · 次 | 0 | 按租户和 Key 更新 Count-Min Sketch 后，估计频率仍低于 `promotion_admission_threshold` 时加一。这是热度筛选，原先的磁盘查询仍可成功。 | [处理][S8831-8846] |
| `master_promotion_rejected_watermark_total` | counter · 次 | 0 | 检查时内存使用率达到或高于 `eviction_high_watermark_ratio`，为避免加剧驱逐压力而拒绝回迁。后台再试仍受该条件限制。 | [处理][S8848-8863] [重试][S8205-8216] |
| `master_promotion_rejected_cap_total` | counter · 次 | 0 | 检查时在途任务数已达到 `promotion_queue_limit`，本次不再入队。该判断使用并发近似值，此处触及的是任务上限，候选集合另有限额。 | [处理][S8911-8927] |

### 9.3 后台重试候选

本提交的[候选常量][H2654-2677]规定全局最多 50,000 条候选，按最近一次刷新计算 300 秒有效期，准入重试上限为 64 次。[常规扫描][S8111-8141]每轮最多查看 64 个分片、收集 128 个已到重试时间的候选。新需求可[刷新既有条目][S7954-7971]并将准入重试次数清零。

| 指标名 | 类型与单位 | 快照值 | 统计口径与解读 | 源码依据 |
|---|---|---:|---|---|
| `master_promotion_candidate_recorded_total` | counter · 条 | 0 | 真正新增一条候选记录时加一。水位过高、在途已满、可重试的推送或执行错误均可触发。刷新已有记录不会增加此计数。 | [处理][S7948-8003] [条件][S8017-8021] [执行][S9311-9326] |
| `master_promotion_candidate_admitted_total` | counter · 次 | 0 | 后台扫描候选并成功让任务入队时加一。这些成功也计入回迁准入总数，两项不能相加，且此时数据仍未完成回迁。 | [处理][S8205-8216] [总数][S8979-8984] |
| `master_promotion_candidate_admission_rejected_total` | counter · 次 | 0 | 后台重试再次遇到高水位、在途上限或可重试推送失败时加一，并执行退避。一个候选可贡献多次，与具体拒绝原因计数可能重叠。 | [处理][S8017-8056] [扫描][S8205-8218] |
| `master_promotion_candidate_expired_evaluated_total` | counter · 条 | 0 | 发生过准入重试的候选超过有效期或用完重试次数后移除。退避处理和扫描都可能触发，表示放弃本轮候选，不等于在途任务超时。 | [退避][S8035-8056] [扫描][S8145-8164] |
| `master_promotion_candidate_expired_unevaluated_total` | counter · 条 | 0 | 清理时已过期且 `retry_count == 0`。可检查扫描预算能否在有效期内覆盖分片。刷新会重置该计数，因此不能断言该 Key 历史上从未被扫描。 | [处理][S8145-8164] [刷新][S7954-7971] |
| `master_promotion_candidate_dropped_limit_total` | counter · 次 | 0 | 新增候选时全局候选槽位已满，无法记录该条重试需求。它衡量候选集合压力，和已入队任务达到上限分属不同阶段。 | [处理][S7973-7999] [结构][H2654-2666] |

<a id="ha"></a>

## 10. 构建信息与高可用（HA）

[高可用设计][haDoc]将主节点写入操作日志（OpLog）与备节点按序回放分开。此处读到的是被抓取进程的本地状态。[HA 指标初始化][J119-141]将表中的六个 HA 值置零，并在[导出时][J383-405]写出。仅凭这些零值无法确认有没有启用 HA，也无法证明主备已同步。

| 指标名 | 类型与单位 | 快照值 | 统计口径与解读 | 源码依据 |
|---|---|---:|---|---|
| `mooncake_build_info` | gauge · 标识 | 1 | 值固定为 1，读取标签才有版本意义。本次 `display_version="0.3.13 (git: 78566d45)"` 标识构建，`version="2.0.0"` 标识 RPC 兼容版本。 | [计数][M488-497] [版本][V7-19] |
| `ha_oplog_last_sequence_id` | gauge · 序号 | 0 | 设计上报告主节点最后写入的 OpLog 序号，用来定位日志进度。**本版未见业务代码调用该赋值函数**，值为 0 不能证明主节点没有写入。 | [定义][J17-30] [赋值][J145-151] |
| `ha_oplog_applied_sequence_id` | gauge · 序号 | 0 | 备节点按预期顺序成功应用一条日志后，写入该条的序号。已处理的旧条目被跳过，超前的条目被拒绝。该值描述回放位置，不能当作耗时。 | [读取][B143-161] [应用][O45-98] |
| `ha_oplog_standby_lag` | gauge · 条 | 0 | 设计上表示备节点落后主节点的日志条数，单位为条。**本版未见业务代码调用该赋值函数**，导出时也没有用两侧序号自动求差。0 不能作追平证据。 | [赋值][J161-167] [导出][J383-405] |
| `ha_oplog_pending_entries` | gauge · 条 | 0 | 设计上表示等待补齐顺序的日志条目数。**本版未见业务代码调用该赋值函数**，当前回放遇到超前序号会返回错误，故 0 不能排除日志缺口。 | [赋值][J169-175] [顺序][B147-160] [校验][O46-60] |
| `ha_pending_mutation_queue_size` | gauge · 项 | 0 | 设计上表示等待重试写入 etcd 的变更数。**本版未见业务代码调用该赋值函数**，不能将它当作写入重试总数，也不能凭 0 排除持久化异常。 | [定义][J17-30] [赋值][J177-183] |
| `ha_standby_state` | gauge · 状态码 | 0 | 热备服务发生状态转换时，以新状态的枚举值覆盖旧值。此处 0 对应 STOPPED，也可能仅是初值。判断是否能提供服务应同时查看 `/health`。 | [状态][F26-46] [枚举][E49-76] |

**备节点状态码**　`0 STOPPED` 停止，`1 CONNECTING` 连接中，`2 SYNCING` 初始同步，`3 WATCHING` 持续跟进日志，`4 RECOVERING` 恢复同步，`5 RECONNECTING` 重连，`6 PROMOTING` 升主中，`7 PROMOTED` 已升主，`8 FAILED` 无法恢复。这里的升主与第 9 节的数据回迁含义不同。[状态定义][E49-76]

## 核对范围与资料

- [Mooncake 官方监控文档](https://kvcache-ai.github.io/Mooncake/getting_started/observability.html)说明 Master 的日志、Prometheus 和健康检查接口。[Store 设计][store]、[部署参数][ttl]、[SSD 卸载][ssd]以及[高可用设计][haDoc]均链接到与快照提交一致的官方文档源文件。
- **逐项核对**　先按 `# TYPE` 和原始样本取名、类型、标签与值，再检查 [Master 指标定义][M17-498]、[Master 输出列表][M1825-2000]和 [HA 输出列表][J383-405]，最后沿 [HTTP 响应构建][A377-385]、RPC 包装和业务处理路径核实增减条件。保留原始下划线，包括 `mem_cache_hit_nums_` 等名称末尾的下划线。只收录快照中实际出现的指标。
- **“未见更新调用”的范围**　对该提交的非测试代码检索 `inc_ping_failures`、`inc_remove_all_failures`、`set_oplog_last_sequence_id`、`set_oplog_standby_lag`、`set_oplog_pending_entries` 与 `set_pending_mutation_queue_size`，只找到声明与实现。对这六项，表中分别说明了定义的用途和本版的限制。分析依据为静态源码和一次 HTTP 采样，未在目标集群回放流量。

[A377-385]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_admin_service.cpp#L377-L385
[A547-554]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_admin_service.cpp#L547-L554
[B143-161]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/ha/oplog/oplog_batch_standby_reader.cpp#L143-L161
[B147-160]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/ha/oplog/oplog_batch_standby_reader.cpp#L147-L160
[C4736-4758]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/client_service.cpp#L4736-L4758
[C4736-4768]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/client_service.cpp#L4736-L4768
[C4973-4986]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/client_service.cpp#L4973-L4986
[D289-299]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/include/replica.h#L289-L299
[D708-734]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/include/replica.h#L708-L734
[E49-76]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/include/standby_state_machine.h#L49-L76
[F26-46]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/hot_standby_service.cpp#L26-L46
[G1392-1402]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/segment.cpp#L1392-L1402
[G99-118]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/segment.cpp#L99-L118
[G99-144]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/segment.cpp#L99-L144
[H1075-1110]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/include/master_service.h#L1075-L1110
[H2214-2226]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/include/master_service.h#L2214-L2226
[H2214-2228]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/include/master_service.h#L2214-L2228
[H2654-2666]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/include/master_service.h#L2654-L2666
[H2654-2677]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/include/master_service.h#L2654-L2677
[H2831-2845]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/include/master_service.h#L2831-L2845
[H2835-2852]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/include/master_service.h#L2835-L2852
[H2846-2855]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/include/master_service.h#L2846-L2855
[I660-669]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/include/master_metric_manager.h#L660-L669
[J119-141]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/ha_metric_manager.cpp#L119-L141
[J145-151]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/ha_metric_manager.cpp#L145-L151
[J161-167]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/ha_metric_manager.cpp#L161-L167
[J169-175]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/ha_metric_manager.cpp#L169-L175
[J17-30]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/ha_metric_manager.cpp#L17-L30
[J177-183]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/ha_metric_manager.cpp#L177-L183
[J383-405]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/ha_metric_manager.cpp#L383-L405
[L2858-2875]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/real_client.cpp#L2858-L2875
[M1000-1005]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_metric_manager.cpp#L1000-L1005
[M1042-1047]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_metric_manager.cpp#L1042-L1047
[M1072-1164]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_metric_manager.cpp#L1072-L1164
[M1167-1177]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_metric_manager.cpp#L1167-L1177
[M1510-1518]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_metric_manager.cpp#L1510-L1518
[M17-498]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_metric_manager.cpp#L17-L498
[M1825-2000]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_metric_manager.cpp#L1825-L2000
[M1940-1946]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_metric_manager.cpp#L1940-L1946
[M2010-2068]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_metric_manager.cpp#L2010-L2068
[M488-497]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_metric_manager.cpp#L488-L497
[M548-561]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_metric_manager.cpp#L548-L561
[M761-799]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_metric_manager.cpp#L761-L799
[M771-790]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_metric_manager.cpp#L771-L790
[M793-799]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_metric_manager.cpp#L793-L799
[M818-855]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_metric_manager.cpp#L818-L855
[O45-98]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/ha/oplog/oplog_applier.cpp#L45-L98
[O46-60]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/ha/oplog/oplog_applier.cpp#L46-L60
[R101-117]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L101-L117
[R1061-1113]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L1061-L1113
[R1061-1209]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L1061-L1209
[R1115-1161]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L1115-L1161
[R1163-1209]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L1163-L1209
[R119-155]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L119-L155
[R1211-1233]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L1211-L1233
[R1235-1256]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L1235-L1256
[R1258-1279]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L1258-L1279
[R1281-1341]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L1281-L1341
[R1328-1340]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L1328-L1340
[R1346-1368]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L1346-L1368
[R1370-1391]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L1370-L1391
[R1393-1400]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L1393-L1400
[R1402-1413]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L1402-L1413
[R1415-1425]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L1415-L1425
[R1448-1459]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L1448-L1459
[R157-195]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L157-L195
[R197-234]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L197-L234
[R236-261]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L236-L261
[R262-282]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L262-L282
[R284-331]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L284-L331
[R334-362]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L334-L362
[R364-385]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L364-L385
[R387-409]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L387-L409
[R411-432]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L411-L432
[R435-532]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L435-L532
[R44-52]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L44-L52
[R466-497]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L466-L497
[R536-573]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L536-L573
[R576-617]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L576-L617
[R622-643]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L622-L643
[R622-689]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L622-L689
[R691-743]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L691-L743
[R691-824]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L691-L824
[R749-787]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L749-L787
[R789-824]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L789-L824
[R828-846]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L828-L846
[R848-866]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L848-L866
[R868-894]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L868-L894
[R896-922]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L896-L922
[R925-937]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L925-L937
[R958-969]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L958-L969
[R988-1022]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/rpc_service.cpp#L988-L1022
[S1015-1047]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L1015-L1047
[S1027-1040]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L1027-L1040
[S10307-10340]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L10307-L10340
[S1042-1047]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L1042-L1047
[S10526-10534]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L10526-L10534
[S10536-10546]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L10536-L10546
[S10584-10604]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L10584-L10604
[S1062-1088]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L1062-L1088
[S11099-11118]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L11099-L11118
[S11110-11118]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L11110-L11118
[S11323-11349]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L11323-L11349
[S11345-11357]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L11345-L11357
[S11415-11421]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L11415-L11421
[S12414-12474]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L12414-L12474
[S12476-12536]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L12476-L12536
[S12538-12547]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L12538-L12547
[S12549-12559]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L12549-L12559
[S1303-1306]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L1303-L1306
[S1772-1818]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L1772-L1818
[S2599-2691]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L2599-L2691
[S2832-2840]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L2832-L2840
[S2882-2918]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L2882-L2918
[S2889-2905]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L2889-L2905
[S2970-2989]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L2970-L2989
[S3015-3049]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L3015-L3049
[S3481-3530]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L3481-L3530
[S3532-3596]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L3532-L3596
[S3642-3665]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L3642-L3665
[S3766-3788]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L3766-L3788
[S3795-3845]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L3795-L3845
[S3847-3907]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L3847-L3907
[S3855-3906]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L3855-L3906
[S3909-3943]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L3909-L3943
[S4023-4084]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L4023-L4084
[S4023-4085]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L4023-L4085
[S4086-4129]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L4086-L4129
[S4224-4248]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L4224-L4248
[S4297-4383]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L4297-L4383
[S4359-4397]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L4359-L4397
[S4495-4517]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L4495-L4517
[S4625-4654]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L4625-L4654
[S4625-4686]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L4625-L4686
[S4689-4765]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L4689-L4765
[S4959-4998]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L4959-L4998
[S4959-5010]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L4959-L5010
[S5095-5107]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L5095-L5107
[S523-532]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L523-L532
[S5363-5372]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L5363-L5372
[S5651-5684]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L5651-L5684
[S5656-5673]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L5656-L5673
[S5778-5874]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L5778-L5874
[S5896-5934]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L5896-L5934
[S5905-5922]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L5905-L5922
[S5969-6085]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L5969-L6085
[S6144-6216]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L6144-L6216
[S6217-6264]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L6217-L6264
[S6343-6429]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L6343-L6429
[S6444-6528]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L6444-L6528
[S6500-6521]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L6500-L6521
[S6531-6588]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L6531-L6588
[S6590-6621]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L6590-L6621
[S6653-6702]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L6653-L6702
[S7181-7209]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L7181-L7209
[S7424-7444]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L7424-L7444
[S7436-7443]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L7436-L7443
[S7604-7629]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L7604-L7629
[S7948-8003]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L7948-L8003
[S7954-7971]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L7954-L7971
[S7973-7999]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L7973-L7999
[S801-805]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L801-L805
[S8017-8021]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L8017-L8021
[S8017-8056]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L8017-L8056
[S8035-8056]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L8035-L8056
[S8111-8141]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L8111-L8141
[S8145-8164]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L8145-L8164
[S8205-8216]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L8205-L8216
[S8205-8218]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L8205-L8218
[S8831-8846]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L8831-L8846
[S8848-8863]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L8848-L8863
[S8884-8898]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L8884-L8898
[S8911-8927]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L8911-L8927
[S8930-8935]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L8930-L8935
[S8930-8984]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L8930-L8984
[S8971-8984]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L8971-L8984
[S8979-8984]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L8979-L8984
[S905-963]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L905-L963
[S9105-9117]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L9105-L9117
[S9139-9164]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L9139-L9164
[S9201-9227]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L9201-L9227
[S9219-9229]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L9219-L9229
[S9220-9238]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L9220-L9238
[S9256-9293]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L9256-L9293
[S9311-9326]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L9311-L9326
[S9452-9512]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L9452-L9512
[S9682-9715]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L9682-L9715
[S9731-9743]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/master_service.cpp#L9731-L9743
[T113-156]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/src/task_manager.cpp#L113-L156
[V7-19]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/include/version.h.in#L7-L19
[W39-58]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/include/rpc_helper.h#L39-L58
[W49-54]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/mooncake-store/include/rpc_helper.h#L49-L54
[adminRead]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/docs/source/api-reference/http/http-service.md?plain=1#L90-L100
[batchDoc]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/docs/source/getting_started/observability.md?plain=1#L73-L87
[evictDoc]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/docs/source/design/store/mooncake-store.md?plain=1#L622-L683
[haDoc]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/docs/source/deployment/mooncake-store-deployment-guide.md?plain=1#L242-L310
[layers]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/docs/source/design/store/mooncake-store.md?plain=1#L718-L763
[nof]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/docs/source/deployment/mooncake-store-deployment-guide.md?plain=1#L897-L910
[obs]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/docs/source/getting_started/observability.md?plain=1#L24-L171
[offload]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/docs/source/deployment/mooncake-store-deployment-guide.md?plain=1#L670-L688
[prom]: https://prometheus.io/docs/instrumenting/exposition_formats/
[ssd]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/docs/source/design/store/ssd-offload.md?plain=1#L59-L133
[store]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/docs/source/design/store/mooncake-store.md?plain=1#L356-L448
[tasks]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/docs/source/getting_started/observability.md?plain=1#L89-L98
[ttl]: https://github.com/kvcache-ai/Mooncake/blob/78566d459c140956fd15606e102132b1acc83eec/docs/source/deployment/mooncake-store-deployment-guide.md?plain=1#L589-L606
[types]: https://prometheus.io/docs/concepts/metric_types/
