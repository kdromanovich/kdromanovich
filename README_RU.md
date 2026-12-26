# Daniil Karpliuk

**Инженер по ИИ и автоматизации** · Вьетнам, UTC+7 · Открыт к полностью удалённой работе

Разрабатываю сервисы на Python и автоматизации в n8n. Соединяю бизнес-системы, настраиваю поиск по документам и передаю ответственные решения на проверку человеку.

[Почта](mailto:kdromanovich1@gmail.com) · [Telegram](https://t.me/kdromanovich) · [English](https://github.com/kdromanovich/kdromanovich)

Примеры работают локально на вымышленных данных без платных ключей. Для начала можно [найти причину расхождения в три доллара](https://github.com/kdromanovich/settlefold/blob/main/docs/demo.gif).

## Три инженерных вопроса

| Вопрос | Проект | Как проверить |
|---|---|---|
| Всегда ли помогает гибридный поиск? | [RAG Knowledge Assistant](https://github.com/kdromanovich/rag-knowledge-assistant/blob/main/README_RU.md) · FastAPI, pgvector, Redis · [Демо, 48 с](https://github.com/kdromanovich/rag-knowledge-assistant/blob/main/docs/demo.gif) | [90 размеченных вопросов](https://github.com/kdromanovich/rag-knowledge-assistant/blob/main/docs/evaluation.md). При индексации по восемь статей MiniLM поставила нужную страницу первой в 52 из 58 случаев с ответом, гибридный поиск — в 50. Порог MiniLM прошли 40 из 58. |
| Может ли одинаковая доля успеха скрыть ошибку агента? | [Traceweigh](https://github.com/kdromanovich/traceweigh/blob/main/README_RU.md) · CLI и библиотека на Python · [Демо, 41 с](https://github.com/kdromanovich/traceweigh/blob/main/docs/demo.gif) | Обе версии прошли 3 проверки из 4. Новая запросила [400 центов при согласованных 200](https://github.com/kdromanovich/traceweigh/blob/main/examples/returns/candidate.jsonl#L3). [Причина отказа](https://github.com/kdromanovich/traceweigh/blob/main/docs/blocked.md) · [Опыт с моделью на 64 обращениях](https://github.com/kdromanovich/traceweigh/blob/main/docs/routing.md). |
| Что делать при сбое уведомления? | [AI Integration Service](https://github.com/kdromanovich/ai-integration-service/blob/main/README_RU.md) · PostgreSQL, Celery · [Демо, 43 с](https://github.com/kdromanovich/ai-integration-service/blob/main/docs/demo.gif) | [32 запроса создали одно задание](https://github.com/kdromanovich/ai-integration-service/blob/main/docs/drill.md). Повтор уведомления не запустил обработку заново. Получателю тоже нужно распознавать повторы. |

## Бизнес-процессы

- [InvoiceGuard](https://github.com/kdromanovich/invoiceguard-n8n-invoice-processing/blob/main/README_RU.md) сверяет счета с заказами и поставками. [На одну единицу товара пришло два счёта](https://github.com/kdromanovich/invoiceguard-n8n-invoice-processing/blob/main/docs/demo.txt). Один стал черновиком, второй ушёл на проверку. Оплаты нет.
- [Multi-Agent Business Assistant](https://github.com/kdromanovich/multi-agent-business-assistant/blob/main/README_RU.md) [возобновил процесс LangGraph после сбоя](https://github.com/kdromanovich/multi-agent-business-assistant/blob/main/docs/demo.txt). Расчёт сохранился. Проверяющий дважды подтвердил один черновик. Сервис записал решение один раз. Отправки нет.
- [Settlefold](https://github.com/kdromanovich/settlefold/blob/main/README.ru.md) сверяет две CSV-выгрузки в SQLite. [Исправление возврата с 8 до 11 долларов](https://github.com/kdromanovich/settlefold/blob/main/README.ru.md#демонстрация) блокирует повторное закрытие до устранения расхождения.
- [AI Content Operations](https://github.com/kdromanovich/ai-content-operations-platform/blob/main/README_RU.md) отслеживает согласование и [13 подтверждений публикации](https://github.com/kdromanovich/ai-content-operations-platform/blob/main/docs/demo.txt). Последняя ссылка приходит с задержкой. Система не проверяет доступность для зрителей.

## Другие инструменты

[AckLab](https://github.com/kdromanovich/acklab/blob/main/README.ru.md) проверяет повторы HTTP-запросов на TypeScript. [Смена ключа привела к созданию второго билета](https://github.com/kdromanovich/acklab/blob/main/docs/demo.gif). [Scanpair](https://github.com/kdromanovich/scanpair/blob/main/README_RU.md) [показывает пропуски и возможные повторы](https://github.com/kdromanovich/scanpair/blob/main/docs/review.png) до индексации сканов.

[RevenueFlow](https://github.com/kdromanovich/revenueflow-n8n-lead-orchestration/blob/main/README_RU.md) распределяет заявки и [учитывает сбой оповещения](https://github.com/kdromanovich/revenueflow-n8n-lead-orchestration/blob/main/docs/demo.txt). [PulseOps](https://github.com/kdromanovich/pulseops-n8n-api-reliability/blob/main/README_RU.md) [закрывает инцидент после двух успешных проверок](https://github.com/kdromanovich/pulseops-n8n-api-reliability/blob/main/docs/demo.txt). [MarketPulse](https://github.com/kdromanovich/marketpulse-n8n-marketplace-trend-radar/blob/main/README_RU.md) [показывает вклад факторов в оценку товаров](https://github.com/kdromanovich/marketpulse-n8n-marketplace-trend-radar/blob/main/docs/demo.txt) по одному запросу.

При разработке, тестировании и ревью использую Codex и другие ИИ-инструменты. Для обсуждения пилота [напишите](mailto:kdromanovich1@gmail.com), как устроен процесс, какая ошибка повторяется и какой результат нужен. Конфиденциальные данные присылать не нужно.
