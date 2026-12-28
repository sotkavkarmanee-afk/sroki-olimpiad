# Бот «Сроки олимпиад»: конфиденциальность

Автор: Сроки олимпиад

«Сроки олимпиад» (@sroki_ol_bot) это закрытый Telegram-бот для небольшой группы учениц и их преподавателя. Он присылает сводку сроков олимпиад по обществознанию и праву и напоминает о регистрации. Бот работает на Google Apps Script.

**Какие данные Google использует бот.** Только одну таблицу, к которой он привязан: таблицу сроков олимпиад. Он читает сроки и ставит отметку о регистрации, когда ученица нажимает кнопку. Другие файлы, почту, контакты и календарь бот не видит.

**Что бот хранит.** Telegram ID и имя участницы, отметки о регистрации в той же таблице, свои настройки. Всё хранится в аккаунте Google владельца бота.

**Куда передаются данные.** В Telegram: личные сообщения и сводка в закрытом канале группы, где участницы видят отметки друг друга. В Google Gemini: только если включены ответы на вопросы, тогда туда уходят вопрос и сроки этой ученицы. Данные не продаются, не используются для рекламы и не передаются никому за пределами группы.

**Удаление данных.** Напишите владельцу бота.

**In English.** "Sroki olimpiad" is a private Telegram bot for a small group of students and their teacher. It reads one Google Sheet with olympiad deadlines and writes registration marks to it. It stores participants' Telegram ID and name, these marks and its settings in the owner's Google account. Data is sent to Telegram, including a summary in the group's private channel, and to Google Gemini only if question answering is on. Data is not sold, used for ads or shared outside the group. To delete your data, contact the bot owner.
