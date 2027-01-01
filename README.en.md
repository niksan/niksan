![Aleksandr Nikulin · NikSan · Local LLMs, CUDA and web development](assets/header-en.svg)

<p align="center">
  <strong><a href="https://niksan.ru/">niksan.ru</a></strong> &nbsp; · &nbsp;
  <strong><a href="https://t.me/niksan_dev">Telegram · саня_пишет</a></strong> &nbsp; · &nbsp;
  <strong><a href="https://www.youtube.com/@niksan_ru">YouTube</a></strong> &nbsp; · &nbsp;
  <a href="https://github.com/niksan/niksan/blob/main/README.md">Русский</a>
</p>

Hi, I’m Aleksandr. I build [web apps, bots and integrations](https://niksan.ru/portfolio/). I also like finding out how far I can push a single **RTX 3090 with 24 GB of VRAM** by tracing where the time goes for each token.

## My work on Strata

I work on local inference for Qwen4 and Muse Glimmer 1.5 in [my fork of Strata](https://github.com/niksan/Strata). I added a token cache for long documents. When you change your question about the same document, the engine can skip tokenizing the document again.

I test changes on Python problems and long conversations from LongBench v2. I measure time to first token and generation speed separately, then check the answers. [Methodology and results →](https://github.com/niksan/Strata/blob/main/docs/muse-3090/benchmarks.md)

## Experiments in Russian

- **[How Qwen4 reached 1,000 tokens per second](https://t.me/niksan_dev/66)** on a one-line edit. Writing code from scratch on the same GPU came in at 342.
- **[Five Muse quantizations on 19 long conversations](https://t.me/niksan_dev/74)**. IQ3_S, Q6 and Q8 each got 16 answers right and missed the same three.
- **[Turning photos into 3D models on a home PC](https://www.youtube.com/watch?v=DCVUPdrX6kE)**. I ran the same 26 photos through Pixal3D and TRELLIS.2 and put the results side by side.

For work inquiries, [get in touch through NikSan](https://niksan.ru/contacts/).
