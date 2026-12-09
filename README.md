<div align="center">

# Базаров Михаил

### Data Scientist

<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=22&pause=1000&color=58A6FF&center=true&vCenter=true&width=700&lines=Data+Scientist;Hypothesis+%E2%86%92+experiment+%E2%86%92+reproducible+code" alt="Typing SVG" />
</p>

[![Telegram](https://img.shields.io/badge/Telegram-@DSt06-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/DSt06)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/michail-bazarov-835bb23b8/)
[![Email](https://img.shields.io/badge/Email-mixailbaz%40yandex.ru-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:mixailbaz@yandex.ru)

[![Резюме](https://img.shields.io/badge/Resume-PDF-58A6FF?style=flat-square)](https://drive.google.com/file/d/1nyOEVTLhHS8aTqN2elpOjj_u6JTcQY80/view?usp=sharing)

</div>

---

## About

Работаю с данными: формулирую гипотезу, проверяю статистически, разбираю ошибки и на них строю следующую итерацию. Опыт с непараметрическими критериями, корректной постановкой A/B-тестов, методами информационного поиска и ранжирования.

Параллельно собираю AI-продукты в проде: RAG-пайплайны, агентские системы с инструментами и памятью, интеграции с внешними сервисами. Fullstack-бэкграунд позволяет довести решение от данных до работающего интерфейса самостоятельно.

Каждый проект довожу до воспроизводимого кода с тестами и CI. Читаю англоязычные научные статьи и документацию.

Учусь на 3 курсе ГУАП (Программная инженерия, выпуск 2028). Санкт-Петербург.

---

## Featured Projects

### [Кандидатогенерация и ранжирование услуг](https://github.com/MishelBazarov/Avito_NLP_LLM)

`Python` `PyTorch` `sentence-transformers` · тестовое Avito DS Bootcamp · сентябрь 2026

- Собрал двухэтапный поиск на корпусе из 189 тыс. объявлений с BM25, дообученным bi-encoder и градиентным бустингом.
- **Recall@50 = 0.906** на скрытой тестовой выборке. Исправление подготовки данных подняло результат с 0.750 до 0.905 без изменения модели.

### [Поиск статей справки для RAG](https://github.com/MishelBazarov/avito-help-search)

`Python` `rank_bm25` `scikit-learn` `pymorphy3` · тестовое Avito DS Bootcamp, NLP & LLM · июль 2026

Двухступенчатый поиск: отбор кандидатов лексическими сигналами и переранжирование обучаемой моделью. Метрика `MAP@10`.

- четыре сигнала поиска: BM25 по леммам, символьный и словесный TF-IDF, LSA; реранкер на градиентном бустинге поверх скоров, рангов и пересечений с запросом
- разбор ошибок показал, что промахи концентрируются на статьях-хабах, где нужный фрагмент тонет в длинном документе, отсюда разбиение на пересекающиеся пассажи с агрегацией по максимуму
- честная оценка: 5-fold CV с разбиением **по запросам**, а не по строкам-кандидатам, проверка на нескольких сидах, чтобы не принять шум за прирост
- **MAP@10 0.42 → 0.60** на CV, **0.564** на скрытой тестовой выборке платформы
- абляция признаков: IDF-взвешенные пересечения дали нулевой вклад и ломали воспроизводимость, поэтому в финальный набор не вошли
- пайплайн детерминирован, повторный прогон даёт побайтово идентичный `answer.csv`

### [A/B-тест алгоритма рекомендаций](https://github.com/MishelBazarov/marketplace-ab-test)

`Python` `SQL` `PostgreSQL` `SciPy` `Plotly Dash` `Docker` · сентябрь – октябрь 2025

Полный цикл эксперимента, от дизайна до раскатки.

- power analysis до запуска: 22 848 пользователей на группу, 14 дней
- SRM-тест, A/A-тест на pre-period, калибровка FPR на 1000 пересплитах (5.5% при заявленных 5%)
- дельта-метод (cluster-robust variance) для корректности при рандомизации на уровне пользователя и метрике на уровне событий
- прирост конверсии **+10.1%** (p=2.5e-18) и среднего чека **+5.5%** (p=0.0001) с поправкой Бенджамини-Хохберга, guardrail-метрика не пострадала
- дашборд на Plotly Dash, задеплоенный в Docker

### [Avito Demand Prediction](https://github.com/MishelBazarov/avito-demand-prediction)

`pandas` `scikit-learn` `SciPy` `SHAP` `Optuna` · июнь – август 2025

Статистический анализ рынка на 1.5 млн объявлений и двухэтапная модель прогноза сделок.

- Kruskal-Wallis и попарный Mann-Whitney с поправкой Бенджамини-Хохберга: гипотеза о влиянии региона на цену не подтвердилась, эффект категории (ε²=0.55) оказался в **32 раза сильнее** регионального (ε²=0.017)
- выявил два парадокса Симпсона, когда зависимость на общей выборке разворачивалась внутри сегментов
- двухэтапная модель (классификация и регрессия) на zero-inflated таргете с 65% нулей; leakage-safe target encoding вне фолда, TF-IDF+SVD
- **RMSE снижен на 13%** (0.226 против 0.260), **ROC-AUC 0.815**
- доведено до production: модульный пакет, 17 pytest-тестов, CI на GitHub Actions, CLI-инференс, SHAP-интерпретация
- бизнес-оценка: топ-20% объявлений по скору содержат 43% сделок (lift 2.14x)

### Хакатон Московского транспорта

`Python` `CatBoost` `FastAPI` `PostgreSQL` `Docker` · сентябрь 2026

- Построил почасовой прогноз посадок для 10 трамвайных маршрутов по данным около 60 млн валидаций. **WAPE 9.5%** против 10.9% у сезонного бейзлайна.
- Упаковал модель в сервис на FastAPI с PostgreSQL и Docker Compose.

### ЛЦТ 2026, кейс «Билайн Бизнес»

`Python` `MLX` `LoRA` `Ollama` · сентябрь 2026

- Дообучил Qwen3.5-2B через LoRA и запустил локального помощника для выездных инженеров.
- В RAG по регламентам нужный раздел попал в топ-4 по всем 47 тестовым вопросам.

---

## Tech Stack

| Область | Инструменты |
|---|---|
| **Data / ML** | pandas · numpy · scikit-learn · SciPy · градиентный бустинг · кросс-валидация · Optuna · SHAP |
| **Статистика** | проверка гипотез · непараметрические критерии · поправки на множественные сравнения · power analysis · дельта-метод · A/B-тесты |
| **NLP / IR** | BM25 · TF-IDF · лемматизация (pymorphy3) · LSA · переранжирование · MAP@k · RAG |
| **AI / LLM** | LLM API (OpenAI, Anthropic, Gemini) · AI-агенты (инструменты, память) · чат-боты · MCP · vLLM · LoRA/QLoRA · Ollama |
| **AI-кодинг** | Cursor · Claude Code |
| **Backend** | Node.js · NestJS · PostgreSQL · REST API |
| **Frontend** | React · TypeScript |
| **Languages** | Python · SQL · TypeScript |
| **Tools** | FastAPI · Pydantic · n8n · Git · GitHub Actions · Docker · pytest · Jupyter · matplotlib · Plotly Dash |

---

## Experience

**Data Scientist · ZOLT Agency** — май 2026 – наст. время
Отвечаю за техническую часть AI-продуктов агентства, от архитектуры до запуска в продакшен: LLM-ассистенты и чат-боты, RAG-пайплайны и базы знаний, агентские системы с инструментами и памятью, интеграции с мессенджерами, CRM и внешними API. После релиза веду мониторинг и оптимизацию сценариев по логам. Запускаю модели через vLLM, автоматизирую сценарии в n8n.

**Data Analyst · AgentAPI** (ноябрь 2025 – октябрь 2026)

- Выстроил расчёт продуктовых метрик на SQL (PostgreSQL) и Python (pandas). Отслеживал активных пользователей, удержание и потребление токенов по моделям.
- Считал маржу на запрос и сравнивал выгодность моделей по тарифам за миллион входных и выходных токенов.
- Собрал дашборды и регулярные отчёты. После оптимизации SQL-запросов дашборд стал загружаться примерно на 30% быстрее.


---

<div align="center">
<sub>Санкт-Петербург · Open to Data Science / ML Research / AI Engineering</sub>
</div>
