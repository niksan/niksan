![Aleksandr Nikulin · NikSan · Local LLMs, CUDA and web development](assets/terminal-en.svg)

<p align="center">
  <strong><a href="https://github.com/niksan/Gagarin">Gagarin (private)</a></strong> &nbsp; · &nbsp;
  <strong><a href="https://niksan.ru/">niksan.ru</a></strong> &nbsp; · &nbsp;
  <strong><a href="https://t.me/niksan_dev">Telegram</a></strong> &nbsp; · &nbsp;
  <strong><a href="https://www.youtube.com/@niksan_ru">YouTube</a></strong> &nbsp; · &nbsp;
  <a href="https://github.com/niksan/niksan/blob/main/README.ru.md">Русский</a>
</p>

Hi, I’m Aleksandr. I build [web apps, bots and integrations](https://niksan.ru/portfolio/) at NikSan. I also like finding out how far I can push a single **RTX 3090 with 24 GB of VRAM**.

## [Gagarin ↗](https://github.com/niksan/Gagarin)

I’m building **Gagarin**, a local inference engine for Qwen4, Muse Glimmer 1.5 and Mistral 5 NemoChonk Nano.

To speed up follow-up questions, I added a token cache for Muse. You can ask ten questions about a long document, and the engine only has to tokenize it once.

I test changes on Python problems and long conversations from LongBench v2. I measure time to first token and generation speed separately, then check whether the answers changed.

## Experiments

A few of my write-ups and videos in Russian.

- **[How Qwen4 hit 1,000 tokens per second](https://t.me/niksan_dev/66)** on a one-line edit. Writing code from scratch on the same GPU, it reached 342 tokens per second.
- **[Five Muse quantizations on 19 long conversations](https://t.me/niksan_dev/74)**. IQ3_S, Q6 and Q8 each got 16 answers right and missed the same three.
- **[Turning photos into 3D models on a home PC](https://www.youtube.com/watch?v=DCVUPdrX6kE)**. I ran the same 26 photos through Pixal3D and TRELLIS.2 and put the results side by side.

For work inquiries, [get in touch through NikSan](https://niksan.ru/contacts/).
