# vLLM 与 Mooncake 的 Prometheus 指标

| 采集对象 | 接口 | 资料 |
| --- | --- | --- |
| PD 实例的各个 rank | 每个 rank 的 `/metrics` | [153 个指标名](./pd-ranks/metrics-final.txt) |
| Mooncake Store Master（`mooncake_master`） | `:9003/metrics` | [136 个指标的说明](./mooncake-master/mooncake_metrics.md)和[采集快照](./mooncake-master/metrics.txt) |

## 如何查阅

- **PD 实例**　按 rank 查看请求排队、首 token 延迟和 KV 缓存使用率。清单只列指标名，其中 122 个以 `vllm:` 开头。总数包含 Prometheus 抓取时生成的 `up` 和 4 个 `scrape_` 指标。不同 rank 实际暴露的指标可能不同。
- **Mooncake Master**　查看共享内存池容量、对象数和活跃客户端数。快照包含 114 个 counter 和 22 个 gauge。按指标名和标签组合统计，共有 262 条时间序列。

说明文档提到 `master_batch_put_end_items_total` 有重复记录。当前[快照第 400 至 405 行](./mooncake-master/metrics.txt#L400-L405)中，该指标只有一条样本，下一项是 `master_batch_put_end_failed_items_total`。
