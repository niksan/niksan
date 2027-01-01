![Александр Никулин · NikSan · Локальные LLM, CUDA и веб-разработка](assets/terminal.svg)

<p align="center">
  <strong><a href="https://github.com/niksan/Gagarin">Gagarin (закрытый)</a></strong> &nbsp; · &nbsp;
  <strong><a href="https://niksan.ru/">niksan.ru</a></strong> &nbsp; · &nbsp;
  <strong><a href="https://t.me/niksan_dev">Telegram · саня_пишет</a></strong> &nbsp; · &nbsp;
  <strong><a href="https://www.youtube.com/@niksan_ru">YouTube</a></strong> &nbsp; · &nbsp;
  <a href="https://github.com/niksan/niksan/blob/main/README.md">English</a>
</p>

Привет, я Саня. Делаю [веб-сервисы, ботов и интеграции](https://niksan.ru/portfolio/). А ещё мне интересно, сколько можно выжать из одной **RTX 3090 с 24 ГБ памяти**, если разобраться, куда уходит время на каждом токене.

## [Gagarin ↗](https://github.com/niksan/Gagarin)

Разрабатываю движок для локального запуска языковых моделей. На своей 3090 уже запускаю через него Qwen4, Muse Glimmer 1.5 и Mistral 5 NemoChonk Nano.

Для Muse добавил кеш токенов. Теперь можно задать десять вопросов по одному длинному документу, а разбить его на токены придётся всего один раз.

Проверяю изменения на задачах по Python и длинных диалогах из LongBench v2. Замеряю время до первого токена и скорость генерации, а потом сверяю ответы.

## Из экспериментов

- **[Откуда у Qwen4 взялись 1 000 токенов в секунду](https://t.me/niksan_dev/66)** — столько вышло при замене одной строки в готовом файле. При написании кода с нуля получилось 342.
- **[Пять квантов Muse на 19 длинных диалогах](https://t.me/niksan_dev/74)** — IQ3_S, Q6 и Q8 дали по 16 правильных ответов. Даже ошибки совпали.
- **[3D-модели по фото на домашнем ПК](https://www.youtube.com/watch?v=DCVUPdrX6kE)** — в видео сравниваю, что получилось у Pixal3D и TRELLIS.2 на одних и тех же 26 снимках.

По работе со мной можно связаться [на сайте NikSan](https://niksan.ru/contacts/).
