我是 Edwin Wang。我做大模型推理系统，也开发辅助阅读数学教材的工具。[English](README.md)

### [Kaifra](https://github.com/EdwinWang831/kaifra) · 大模型推理引擎

我用 PyTorch 实现了连续批处理和共享预填充。以四个关于同一份文档的问题为例，Kaifra 只计算一次开头的 576 个 token，再分别处理每条请求末尾的 46 个。

[![四条输入各有 622 个 token。共享前 576 个 token 后，预填充计算量从 2,488 个 token 降到 760 个。](prefill.svg)](https://github.com/EdwinWang831/kaifra/blob/main/examples/shared_prefill.py)

这批请求的预填充计算量从 **2,488 个 token 降到 760 个**。在 Apple M5 上用 SmolLM2-135M-Instruct 做五轮对照，20 对输出逐 token 一致。

[复现示例](https://github.com/EdwinWang831/kaifra#快速开始) · [分页 KV 缓存](https://github.com/EdwinWang831/kaifra/blob/main/kaifra/models/paged.py) · [GB10 上的 CUDA Graph 对照](https://github.com/EdwinWang831/kaifra/blob/main/benchmarks/README.md)

### [Knotera](https://knotera.cn/) · 数学阅读器

读到证明里没想通的一步，可以把问题和笔记留在那一行旁边。Web 端会对照教材核验模型给出的引文。iPad 端把跨过书脊的一笔保存为整条笔迹，缩放时两边仍能对齐。

[免登录体验](https://demo.knotera.cn/) · [Web 与 FastAPI 后端](https://github.com/EdwinWang831/knotera_web) · [iPad 与 SwiftUI 客户端](https://github.com/EdwinWang831/knotera_ios)
