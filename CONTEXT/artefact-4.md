# Артефакт 4. Список функций от менеджера продукта

## На русском

**Автор:** Том Брэдли, Product Manager

**Последнее изменение:** 3 августа 2026 (за день до увольнения)

**Имя файла:** `AFRICA\_DELIVERY\_FEATURES\_v11\_FINAL\_final2.md`

*Всё, что здесь есть, нужно к запуску. Я всё это обсудил с инвестором. Ничего не выбрасывать, не поговорив с ним. — ТБ*

1. Каталог товаров, неограниченное число категорий, неограниченные атрибуты на категорию.
2. Полнотекстовый поиск с исправлением опечаток на пяти языках.
3. Голосовой поиск на суахили и хауса.
4. ИИ-рекомендации — «покупатели вроде вас также покупали».
5. Live-стримы с покупкой прямо из трансляции и живым чатом.
6. Чат покупателя с продавцом, с автоматическим переводом.
7. Оценки и отзывы с загрузкой фото и видео.
8. Онбординг продавца полностью через WhatsApp* без веб-формы.
9. Онбординг продавца через USSD для тех, у кого нет смартфона.
10. Кабинет продавца с аналитикой продаж, когортным анализом и прогнозом остатков.
11. Оплата: M-Pesa, Flutterwave, Paystack, карта, банковский перевод, наличные при получении.
12. Рассрочка на четыре платежа с собственным кредитным скорингом.
13. Мультивалютный кошелёк с балансом в приложении и переводами между пользователями.
14. Программа лояльности на криптотокенах (просьба инвестора — см. его записку)
15. «Колесо фортуны» на главном экране, награды за ежедневные заходы.
16. Флеш-распродажи с таймерами и резервированием остатков.
17. Движок динамического ценообразования, реагирующий на цены Jumia (парсинг).
18. Отслеживание заказа, живая карта курьера, ETA с точностью до минуты.
19. Доставка в пункты выдачи с видеофиксацией каждой выдачи для разбора споров.
20. Возвраты и рефанды, 30 дней, деньги возвращаются мгновенно в момент оформления возврата.
21. ML-антифрод по заказам, аккаунтам и возвратам.
22. B2B-режим: оптовые цены, коммерческие предложения, счета, отсрочка 30 дней.
23. Партнёрская и реферальная программа с учётом выплат.
24. Офлайн-заказ через USSD и смс для зон без мобильного интернета.
25. PWA и нативный iOS и нативный Android (полный паритет функций во всех трёх).
26. Административный бэк-офис: модерация каталога, KYC продавцов, разбор споров, возвраты, контент.
27. Публичный GraphQL API для партнёрских интеграций.
28. Дашборд для руководства в реальном времени (инвестор просил отдельно).
29. Тёмная тема.

Заметки в конце файла:

- Приоритеты: всё P0. Инвестор выразился однозначно.
- Собственный склад и фулфилмент — инвестор говорит, может быть, на второй год, но CTO хочет закладывать это уже сейчас.
- Раджеш всё время говорит, что доставку надо писать самим, а не интегрировать Sendbox/Sendy. Я был против. Оставил открытым.
- Кто-нибудь должен проверить, законна ли вообще видеофиксация в пунктах выдачи.

---

## На английском

**Author:** Tom Bradley, Product Manager

**Last modified:** 3 August 2026 (one day before resignation)

**File name:** `AFRICA\_DELIVERY\_FEATURES\_v11\_FINAL\_final2.md`

*Everything here is required for launch. I've discussed all of it with the investor. Do not cut anything without talking to him first. — TB*

1. Product catalogue, unlimited categories, unlimited attributes per category.
2. Full-text search with typo tolerance, in five languages.
3. Voice search in Swahili and Hausa.
4. AI recommendation engine — "customers like you also bought".
5. Live-stream shopping with in-stream purchase and live chat.
6. Buyer–seller chat, with automatic translation.
7. Ratings and reviews, with photo and video upload.
8. Seller onboarding entirely over WhatsApp*, no web form.
9. Seller onboarding over USSD for sellers without smartphones.
10. Seller dashboard with sales analytics, cohort analysis and stock forecasting.
11. Payments: M-Pesa, Flutterwave, Paystack, card, bank transfer, cash on delivery.
12. Buy-now-pay-later, four installments, in-house credit scoring.
13. Multi-currency wallet with in-app balance and peer-to-peer transfer.
14. Crypto token loyalty program (investor's request — see his note).
15. Spin-the-wheel gamification on the home screen, daily streak rewards.
16. Flash sales with countdown timers and stock reservation.
17. Dynamic pricing engine reacting to competitor prices scraped from Jumia.
18. Order tracking, live courier map, ETA to the minute.
19. Delivery to pickup points, with video recording of every handover for fraud disputes.
20. Returns and refunds, 30 days, refund issued instantly on return initiation.
21. Fraud detection ML on orders, accounts and returns.
22. B2B mode: bulk pricing, quotes, invoices, 30-day credit terms.
23. Affiliate and referral program with payout tracking.
24. Offline ordering by USSD and SMS for areas without data coverage.
25. Progressive web app and native iOS and native Android (feature parity across all three).
26. Admin back office: catalogue moderation, seller KYC, dispute handling, refunds, content.
27. Public GraphQL API for partner integrations.
28. Real-time executive dashboard (the investor asked for this specifically).
29. Dark mode.

Notes at the bottom of the file:

- Priorities: everything is P0 (priority). The investor was clear.
- Warehouse and own fulfillment — investor says maybe year two, but the CTO wants to design for it now.
- Rajesh keeps saying we should build the delivery and logistic platform ourselves rather than integrate Sendbox/Sendy. I disagreed. Left it open.
- Someone needs to check whether the pickup-point video recording is even legal.

---

* *Принадлежит компании Meta, признанной экстремистской и запрещённой на территории РФ*
