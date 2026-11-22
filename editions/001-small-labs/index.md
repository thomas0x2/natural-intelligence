---
title: "Small Labs"
number: 1
date: 2026-11-08
summary: Working draft of the second issue. What a very small team can now build from scratch.
cover: /art/plates/20-denoising.jpg
coverAlt: A field of noisy dots resolving into the outline of a mountain
coverCredit: "PLATE 20 · Denoising. Pure noise, seven seconds of denoising, a mountain, then noise again."
topics: [ml, tools]
draft: true
---

## Purpose

A short opening note for this edition.

## Building with AI

A faster way to cluster, an inference engine you build yourself one kernel at a time, an agent's eight-hour weight edit turned into one equation, and a model that thinks by running its middle layers three times.

### e-means

![Scattered coloured dots pulled into six clusters, three round blobs and three long filaments](/art/plates/19-embedding-space.jpg "Plate 19 · Embedding space")

k-means is one of the oldest tools in machine learning and one of the most used: it sits under vector search, quantization and deduplication. Nearly everyone still runs Lloyd's algorithm from 1957, which passes over the whole dataset again and again. e-means, from a Meta FAIR team with Matthijs Douze and Hervé Jégou (two of the people behind Faiss), replaces it. It works on mini-batches and moves each centroid by an exponential moving average of the points recently assigned to it.

The useful part is that there is nothing to tune. The authors fitted scaling laws for batch size and decay across 24 datasets, so e-means sets both itself. They report reaching the loss Lloyd's algorithm gets after 25 epochs in 1.2 to 3 epochs, 8 to 15 times faster than Faiss on a CPU and 10 to 45 times faster than Flash-KMeans on a GPU. A [browser playground](https://e-means.github.io/playground.html) lets you watch it converge without installing anything, and it ships inside Faiss, so `from faiss.contrib.e_means import NumpyEmeans` is all it takes on a laptop.

The numbers are the authors' own, from a preprint posted on 6 November 2026. It is built for static datasets, not for targets that move while you train, such as the codebook of a vector-quantized autoencoder (VQ-VAE). The fastest GPU kernels need an A100 or newer, and the very fastest an H100 or H200.

> **Access** · [e-means.github.io](https://e-means.github.io/) · Open source (MIT, part of Faiss); paper CC BY 4.0 · Free · Python with faiss-cpu on any laptop; PyTorch and a recent NVIDIA GPU for the fast path

### samir-vllm

![A neon chip floorplan whose core is a smaller copy of the whole chip](/art/plates/23-chip-die.jpg "Plate 23 · Chip die")

Samir Sarwar wanted to know what happens between a prompt and the next token, so he built a small inference engine for Llama 3.2 1B from scratch in C++17 and CUDA, and filmed it. The build series runs to more than six hours on YouTube, from a first video that follows a prompt through the model to a finale on paged attention. Each part adds one piece: loading the safetensors weights onto the GPU, a byte-pair-encoding (BPE) tokenizer, the embedding, RMSNorm and rotary-position kernels, self-attention, the feed-forward layers, then decode with a key-value (KV) cache, static and continuous batching, and a paged KV cache.

Those last steps are the ideas behind vLLM, the engine that serves a large share of open models, and most people use them without ever seeing them. Here each one is code you can read next to a video that explains it. It is the "how it works" companion to llama.cpp in Edition 000. Sarwar also wrote more than 80 pages of handwritten notes and diagrams, and companion notes for every video.

It is a learning engine, not a server. It runs one model with fixed dimensions and a 2,048-token context, and it is one person's project. The license is split: the engine code is MIT, but the notes, PDFs and other teaching materials are all rights reserved, free for personal reading and study only. The Llama 3.2 weights it runs are weights-available under Meta's community license, and you download them separately.

> **Access** · [github.com/samir-sarwar/samir-vllm](https://github.com/samir-sarwar/samir-vllm) · Open source (MIT code); notes all rights reserved; Llama 3.2 weights-available · Free · An NVIDIA GPU with the CUDA Toolkit, CMake and a C++17 compiler to build it; a browser for the videos

### Weight-space LP

![A dotted terrain with a white path descending into a valley](/art/plates/18-loss-landscape.jpg "Plate 18 · Loss landscape")

Qwen3.5-0.8B, a small open model, often gets stuck repeating itself while it reasons. In *Sparks of Weight-Space Programming* (November 2026), a team at MIT CSAIL had an AI agent fix this by editing the model's weights by hand. After about eight hours of search, it changed 0.016% of the weights and lifted the model's score on MATH-500, a set of competition math problems, from 7.9% to 48.1%. It looked like a machine doing surgery on another machine's mind.

Nathan Barry took the edit apart. It turns out to do one simple thing: in two layers, it pushes the hidden state away from a single "loop direction." Once you know that, choosing which neurons to change and by how much is a sparse linear program, a standard kind of optimization problem. In his write-up it solves in about a minute, matches the agent's benchmark scores within noise, and changes about 8 times fewer weights. A version that finds the loop direction from the model's own repetitive traces, with no LLM involved, gets about 93% of the way. A plain steering vector along the same direction does nearly as well.

That is why we list it. It takes an impressive result and finds the mechanism under it, and it shows how much of "editing a mind" can be ordinary linear algebra. Barry is clear about the limits: one model, one failure mode, and the two layers still come from the agent's work. How to pick layers without an agent is an open question. The solver is his own GPU implementation, and the full evaluations want a CUDA GPU with 24 GB or more.

> **Access** · [nathan.rs](https://nathan.rs/posts/weight-space-lp/) · Open source (MIT, [github.com/nathanrs/weight-space-lp](https://github.com/nathanrs/weight-space-lp)); Qwen3.5-0.8B under its own license · Free · Python 3.12 on an Apple Silicon or CUDA machine for the solve; a 24 GB GPU for the benchmark runs

### Inkling 2 Mini

![Coloured dots swirling around two lobes of the Lorenz attractor, with a white path looping from one lobe to the other](/art/plates/26-strange-attractor.jpg "Plate 26 · Strange attractor")

Most language models get deeper by adding layers. Inkling 2 Mini, from Thinking Machines, gets deeper by going round again. It stores 24 layers, and the middle 12 run three times for every token with the same weights, so 24 layers of weights do 48 layers of work. A learned gate decides how much of the previous pass to carry into the next one, and it starts closed, so training begins from an ordinary model. It is a mixture-of-experts (MoE) model with 26.4 billion parameters in total and 3.4 billion active per token, about 5.4 billion counting the repeats. It reads text and images, writes text, and takes a context of up to 1 million tokens.

It is the first looped model from a frontier lab that you can download and take apart. Thinking Machines says what looping buys and what it does not: "looping improves the model's reasoning, it doesn't enable its weights to store more facts." They report that a non-looped twin needed 140% more inference compute to reach the same loss on long agent traces, and that the looped model can "reason longer without writing its reasoning down", which they point out matters for anyone trying to monitor what a model is thinking. A companion research model that runs one to five passes is listed but not yet open.

It is not a laptop model for everyone. The release is about 20 GB in NVFP4 and MXFP8, and the card asks for 32 GB of memory or an NVIDIA DGX Spark. Community GGUF quantizations go down to about 10 GB, but they are untested on a 16 GB machine and the smallest are low quality. The card warns that it can get stuck in long reasoning loops, states wrong facts with confidence, and "may take destructive actions, such as deleting or overwriting files, without confirmation" in agent use. The weights are Apache 2.0, but the card also links an acceptable use policy that restricts some uses and can change at any time. Training data and training code are not released, and benchmarks are the maker's own.

> **Access** · [huggingface.co/thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) · Open weights (Apache 2.0, plus Thinking Machines' acceptable use policy) · Free · A Mac with 32 GB or more, or a GPU with 32 GB; Transformers, vLLM, SGLang, llama.cpp, Ollama or MLX

## On Your Own Machine

A voice small enough for a browser tab, a model small enough to run an agent on a laptop, and a 16B model on a TV box: a stack that never leaves your own hardware.

### Phonon 31m

![A halftone wave rolling through a field of blue dots](/art/plates/24-grid-wave.jpg "Plate 24 · Grid wave")

A text-to-speech model from Gradium, a voice AI company spun out of the Kyutai research lab in Paris. It has 31 million parameters, not counting its audio tokenizer, and the 8-bit file is about 65 MB. It turns English text into 24 kHz speech, streams as it goes, and needs no server: it runs on a laptop CPU, on a phone or in a browser tab. The weights, the tokenizer and a catalog of about 100 voices are Apache 2.0.

What makes it useful is how many ways in there are. The runtime, ptts, is MIT or Apache 2.0 and comes as a Python package, a command-line tool, Rust and C libraries, and a browser build, with routes to iOS, Android and Home Assistant. One line, `uvx ptts --lang en --voice Easton "Hello from Phonon." -o speech.wav`, gets you a voice. Put it next to llama.cpp and a local model can talk back without sending a word off your machine.

Only this English model is open. The larger 40M Phonon models, including the multilingual one, are CC BY-NC 4.0, so they are weights-available, not open. Quality claims are the maker's own. Long text is split into sentences and spoken one after another, so the intonation does not carry across a paragraph.

> **Access** · [huggingface.co/gradium/phonon-31m-en](https://huggingface.co/gradium/phonon-31m-en) · Open weights (Apache 2.0); runtime open source (MIT or Apache 2.0) · Free · Any laptop, phone or browser

### LFM3-1.7B

![A field of pink strokes turning, wave by wave, to point the same way](/art/plates/21-aligning-field.jpg "Plate 21 · Aligning field")

A small language model from Liquid AI, built to drive an agent on your own hardware. It has 1.7 billion parameters, and most of its 24 layers are not attention at all: 13 are gated short convolutions, with 5 sliding-window and 6 global attention layers in between. That mix is why it is cheap to run. At 4 bits it needs about 1 GB of memory and handles a 256,000-token context. It was post-trained for agent harnesses such as Hermes Agent, Pi and OpenClaw, and for tool calls and structured output.

It ships in every format a local stack wants: GGUF for llama.cpp, Ollama and LM Studio, MLX for Apple Silicon, and ONNX. On a 16 GB laptop it leaves plenty of room for everything else. Pair it with Phonon above and llama.cpp from Edition 000, and you have an agent that reads, acts and talks without a network connection.

It is not open. The LFM Open License lets you use, modify and redistribute it, but any commercial use by a company with US$10 million or more in annual revenue is not licensed (qualified non-profits are exempt). So we call it weights-available. Liquid AI says itself that it is "not recommended for agentic coding or complex multi-step reasoning due to its small size," and suggests retrieval or search for knowledge-heavy tasks. Benchmark claims are the maker's own.

> **Access** · [huggingface.co/LiquidAI/LFM3-1.7B](https://huggingface.co/LiquidAI/LFM3-1.7B) · Weights-available (LFM Open License v1.0; no commercial use by companies with US$10M+ revenue) · Free · Any laptop; llama.cpp, Ollama, LM Studio or MLX

### smolmaxxing

![A Sierpiński carpet in cyan dots: squares with their middle ninth removed, again and again](/art/plates/01-sierpinski-carpet.jpg "Plate 01 · Sierpiński carpet")

How big a language model can you run on a machine with 1 GB of RAM? Mohamed Rashad set out to answer that on two devices most people would throw away: a cheap Xiaomi TV box with about 1 GB of usable memory, and a first-generation iPad Air from 2013. His answer is a 16-billion-parameter model. On the TV box, Ling-mini-2.0, a 16B mixture-of-experts (MoE) model, runs at about 5 tokens per second, and Qwen3.5-2B, a good everyday model, at 7.7.

It is all a patch on llama.cpp, the engine in Edition 000. There are hand-written ARM kernels for 1-bit, 2-bit and ternary weights, a pruned vocabulary that drops output rows a small model rarely uses, and dense weights streamed from flash when they do not fit in RAM. The key trick is an expert pager. An MoE model only uses a few experts per token, so smolmaxxing keeps the popular ones in memory, reads the rest from flash when they are needed and prefetches the next layer's.

The best part is the lab notebook: 160 experiments, failures included, each with what it bought. That makes it a course in where the memory and the time actually go when a model runs. It is also honest about the costs. Experts squeezed to 2 bits lose the thread after about 250 to 300 words until a repeat penalty fixes most of it. The iPad needs a jailbreak, and the model files need the patched llama.cpp, because stock llama.cpp cannot load them. It is one person's project, and so far only these two devices have been measured.

> **Access** · [github.com/hyperionaidev/smolmaxxing](https://github.com/hyperionaidev/smolmaxxing) · Open source (MIT, patches on MIT llama.cpp); each model keeps its own license · Free · An ARM Android device with adb, or a jailbroken iPad on iOS 12; zig, cmake and uv to cross-compile

## Letters

Send corrections, tools we missed and art to the address at the bottom of the email. The best letters run in the next issue.
