I'm Stewart, an AI engineer building practical tools around local models, coding agents, evaluation, and accessibility.

Before working independently, I spent more than 10 years at Microsoft as an Escalation Engineer working on complex Exchange Server issues. That experience shapes how I build: reproduce the problem, understand the failure, and verify the fix.

[Blog and experiments](https://discostew.dev) · [LinkedIn](https://www.linkedin.com/in/stewart-emberton-ab80b39/)

**Open-source contributions**

I contribute to [oMLX](https://github.com/jundot/omlx), an inference server for Apple Silicon. My merged contributions include:

- [Model-owned batch cache conversion](https://github.com/jundot/omlx/pull/3188), fixing how custom model caches enter batched inference.
- [Batching under scheduler contention](https://github.com/jundot/omlx/pull/2752), adjusting scheduling when multiple requests compete with speculative decoding.
- [DeepSeek V4 prefill optimization](https://github.com/jundot/omlx/pull/2563), skipping redundant indexer scoring when every pooled row already fits.

**Selected projects**

[Ground Ball](https://github.com/DiscoStew6082/groundball)  
A local query engine for historical MLB data. Natural-language questions and structured recipes compile into validated query plans and execute against DuckDB. Results include the exact SQL, parameters, and source fingerprints. The primary query path is deterministic and runs offline without an LLM.

[PTT Dictation](https://github.com/DiscoStew6082/ptt-dictation)  
A Windows dictation app with local speech recognition and live text insertion in supported applications. Built with C# and .NET, with Parakeet models behind a replaceable transcription interface and a CPU fallback.

[ObviousSaveMD](https://github.com/DiscoStew6082/ObviousSaveMD)  
A native macOS Markdown editor built with SwiftUI and AppKit. Plain-text files, conservative file loading, and tests for document state and save behavior.

My current work centers on local inference performance, model evaluation, reliable agent workflows, and tools that make computers easier to use.
