# 共享正文投递的多租户占量与消费责任

项目使用合成清册和本地端点观察。两份记录彼此独立，各自从相同初始清册开始。记录中的请求可以未获准。来源也可能在之后才报告真实效果。

## 资料

`examples/inventory.json` 保存已知端点和契约。`examples/shift.jsonl` 与 `examples/contrast.jsonl` 每行一个 JSON 对象。`at` 是观察进入值班端的相对秒数，同一秒内维持原顺序。`kind` 标明记录来源。业务生效时间以事件自己的版本、范围和观测为准。

publish 的 body 是 UTF-8 正文。清册中所列组按主题订阅，required 与 best 的履约口径由组合同给出。ack 的 through 是该读在正文内实际确认的末端位置。disk 和 egress 以实占字节和每窗已发字节分别计，window 从零起固定划分。

## 浏览与检查

在仓库根目录使用 Python 3.11 标准库。

```sh
python3 read_sources.py examples/shift.jsonl
python3 read_sources.py examples/contrast.jsonl
python3 -m unittest discover -s tests -v
```

读取工具按原顺序显示观察。结尾的来源完整性检查只涉及清册和记录。`--kind` 可筛选类型。
