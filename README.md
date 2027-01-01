![Александр Никулин · NikSan · Локальные LLM, CUDA и веб-разработка](assets/header.svg)

<p align="center">
  <strong><a href="https://niksan.ru/">niksan.ru</a></strong> &nbsp; · &nbsp;
  <strong><a href="https://t.me/niksan_dev">Telegram · саня_пишет</a></strong> &nbsp; · &nbsp;
  <strong><a href="https://www.youtube.com/@niksan_ru">YouTube</a></strong> &nbsp; · &nbsp;
  <a href="https://github.com/niksan/niksan/blob/main/README.en.md">English</a>
</p>

Привет, я Саня. Делаю [веб-сервисы, ботов и интеграции](https://niksan.ru/portfolio/). А ещё мне интересно, сколько можно выжать из одной **RTX 3090 с 24 ГБ памяти**, если разобраться, куда уходит время на каждом токене.

## Что я делаю со Strata

В [своём форке Strata](https://github.com/niksan/Strata) работаю над локальным запуском Qwen4 и Muse Glimmer 1.5. Например, я добавил кеш токенов для длинных документов. Меняешь вопрос к тому же тексту — и движку уже не нужно заново разбивать весь документ на токены.

Проверяю изменения на задачах по Python и длинных диалогах из LongBench v2. Отдельно измеряю время до первого токена и скорость генерации, сверяю ответы. [Методика и результаты →](https://github.com/niksan/Strata/blob/main/docs/muse-3090/benchmarks.ru.md)

## Из экспериментов

- **[Откуда у Qwen4 взялись 1 000 токенов в секунду](https://t.me/niksan_dev/66)** — столько вышло при замене одной строки в готовом файле. При написании кода с нуля получилось 342.
- **[Пять квантов Muse на 19 длинных диалогах](https://t.me/niksan_dev/74)** — IQ3_S, Q6 и Q8 дали по 16 правильных ответов. Даже ошибки совпали.
- **[3D-модели по фото на домашнем ПК](https://www.youtube.com/watch?v=DCVUPdrX6kE)** — в видео сравниваю, что получилось у Pixal3D и TRELLIS.2 на одних и тех же 26 снимках.

По работе со мной можно связаться [на сайте NikSan](https://niksan.ru/contacts/).
