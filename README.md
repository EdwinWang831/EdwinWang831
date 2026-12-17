I’m Edwin. I build inference engines and tools for reading mathematics. [中文](README.zh-CN.md)

### [Kaifra](https://github.com/EdwinWang831/kaifra) · LLM inference

Kaifra batches requests as they arrive. In this PyTorch example, four questions share a 576-token prefix. The engine computes it once, then processes the last 46 tokens of each request separately.

[![Four 622-token prompts. Sharing the first 576 tokens reduces prefill from 2,488 to 760 tokens.](prefill.svg)](https://github.com/EdwinWang831/kaifra/blob/main/examples/shared_prefill.py)

Sharing cut prefill work from **2,488 to 760 tokens** in this batch. Across five runs with SmolLM2-135M-Instruct on an Apple M5, all 20 output pairs matched token for token.

[Run the example](https://github.com/EdwinWang831/kaifra/blob/main/README.en.md#quickstart) · [Paged KV cache](https://github.com/EdwinWang831/kaifra/blob/main/kaifra/models/paged.py) · [CUDA Graph benchmarks on GB10](https://github.com/EdwinWang831/kaifra/blob/main/benchmarks/README.md)

### [Knotera](https://knotera.cn/) · Reading mathematics

Knotera keeps questions and notes beside the passage that prompted them. On the web, it checks quotations against the textbook. On iPad, a handwritten stroke can span both pages and stay intact as you zoom.

[Try the demo](https://demo.knotera.cn/) · [Web and FastAPI](https://github.com/EdwinWang831/knotera_web) · [iPad and SwiftUI](https://github.com/EdwinWang831/knotera_ios)
