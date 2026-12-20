# Аналитик данных · SQL, Python, Excel и Power BI

Исследую продажи, поведение покупателей и обработку заказов. В учебных проектах показываю, как проверить расчёты и какие данные нужны, прежде чем принимать решение.

**[Портфолио из пяти проектов](https://github.com/Loker991/analyst-portfolio)** · [Как повторить анализ](https://github.com/Loker991/analyst-portfolio/blob/main/SETUP.md)

## Разбор задачи · Когда подключать оператора?

По данным Olist, при ожидании передачи заказа перевозчику дольше 96 часов доля просроченных доставок составила **12,91%**. При ожидании до 96 часов включительно — **5,51%**. Для сравнения взяты доставленные заказы с корректным интервалом передачи и известными датами.

Эта разница помогает выбрать заказы для проверки. Чтобы выяснить, снизит ли вмешательство оператора число опозданий, предлагаю пилот с контрольной группой и лимитом нагрузки на смену.

[Расчёт в PostgreSQL](https://github.com/Loker991/analyst-portfolio/blob/main/05-business-process/process.sql) · [Схема BPMN](https://github.com/Loker991/analyst-portfolio/blob/main/05-business-process/to-be.svg) · [Требования и критерии приёмки](https://github.com/Loker991/analyst-portfolio/blob/main/05-business-process/REQUIREMENTS.md)

## Другие проекты

| Бизнес-вопрос | Подход и результат |
|---|---|
| [Какие категории повлияли на спад продаж?](https://github.com/Loker991/analyst-portfolio/tree/main/01-sql-marketplace) | **PostgreSQL.** Расчёты по заказам и позициям разделены для защиты от двойного счёта. Три категории объясняют 56,3% чистого снижения оборота Olist в июне 2018 года. |
| [Кому напомнить о повторной покупке?](https://github.com/Loker991/analyst-portfolio/tree/main/02-python-customers) | **Python и pandas.** RFM-сегментация 5 852 клиентов, когортный анализ и проверка правил отбора на историческом срезе. |
| [Почему прибыль отклонилась от плана?](https://github.com/Loker991/analyst-portfolio/tree/main/03-excel-finance) | **Excel и Power Query.** Интерактивный план-факт с изменяемым учебным сценарием. Расчёты по 100 группам сверены в Python. |
| [Где выросли продажи, но снизилась маржа?](https://github.com/Loker991/analyst-portfolio/tree/main/04-power-bi-sales) | **Power BI.** Отчёт с детализацией по территориям и товарам. В Австралии маржа снизилась на 1,77 п. п. В Desktop пройдены 16 проверок DAX. |

[Выполненный ноутбук](https://github.com/Loker991/analyst-portfolio/blob/main/02-python-customers/analysis.ipynb) · [Меры DAX](https://github.com/Loker991/analyst-portfolio/blob/main/04-power-bi-sales/measures.dax) · [Источники и лицензии](https://github.com/Loker991/analyst-portfolio/blob/main/DATA.md)
