# Slack Connector — UI component plan

Источники: `ui-primitives-reference.md`, `UI_INTERFACE_STANDARD.md`, `concepts/panels.md`.
Основано на `POST_CONNECT_EXPERIENCE.md` этого приложения.

## 1. Компоненты

| Экран | Примитивы | Почему именно эти |
|---|---|---|
| Sidebar (left) | `ui.Column`(align="start") + `ui.Text`(workspace name) + `ui.Divider` + navigation `ui.ListItem`(Channels/DMs/Search/Scheduled) + `ui.Button`("App settings") | Без карточек по стандарту; workspace как контекстная метка сверху. |
| Channel Feed (center, `center_overlay=True`) | `ui.List`(messages: author+text+time, без карточной рамки) + `ui.Input`(param_name="message", placeholder="Написать в #channel-name") + `ui.Button`("Отправить") | Обычный список — Slack-лента линейна и хронологична, `Card` тут был бы избыточен. |
| Message Composer (inline внизу Channel Feed) | `ui.TextArea`(rows=3, param_name="message", on_submit=`ui.Call`("send_message")) + `ui.FileUpload`(attachments, multiple=True) | Реальный composer поддерживает вложения через `FileUpload`; ввод текста — `TextArea` (в SDK нет отдельного EmojiPicker, см. `UI_COMPONENT_VOCABULARY.md` §4). |
| Channel List / Search | `ui.List`(searchable=True — встроенный client-side поиск) + `ui.DataTable`(результаты глобального поиска по API: channel/message snippet/date) | `List(searchable=True)` закрывает локальный поиск по каналам — в SDK нет отдельного SearchInput (см. `UI_COMPONENT_VOCABULARY.md` §4); глобальный поиск по sообщениям через API — отдельный `ui.Input`(on_submit=Call) + `DataTable` для результатов. |
| User/Presence Panel | `ui.List`(members with `ui.Badge` online/away/offline) | Статус присутствия — цветовой Badge, стандартный паттерн. |
| Scheduled Messages | `ui.DataTable`(channel, text preview, send_at) + `ui.Button`("Отменить") на строку | Список запланированных сообщений с возможностью отмены. |
| Workflow/Reminder Builder | `ui.Form`(action="schedule_message") + `ui.Select`(channel) + `ui.DatePicker`(param_name="send_date") + `ui.Select`(param_name="send_time", options=часовые слоты) + `ui.TextArea`(message) | `DatePicker` + `Select` времени заменяют несуществующий в SDK DateTimePicker (см. `UI_COMPONENT_VOCABULARY.md` §4). |
| App Settings | `ui.Accordion`([Connections+Disconnect, Default Channel Select, Notification Preferences]) | Централизованные настройки по стандарту. |

## 2. User flow

1. **SESSION INIT** → `__panel__slack_sidebar` рендерит workspace + список каналов,
   `auto_action` открывает последний активный канал (или #general по умолчанию).
2. Клик на канал в sidebar → `ui.Call(channel_id=...)` → центр-панель `slack_feed`
   (`center_overlay=True`) рендерит историю сообщений + composer внизу.
3. Ввод текста в TextArea composer'а → кнопка "Отправить" → `ui.Call(action=send_message)`
   → `refresh_panels=["slack_feed"]` подтягивает новое сообщение в ленту.
4. Раздел "Search" → SearchInput с debounce → DataTable результатов → клик на результат
   → `ui.Call` открывает `slack_feed` с прокруткой к найденному сообщению (через параметр
   `highlight_message_id`).
5. Раздел "Scheduled" → DataTable запланированных → кнопка "Отменить" на строке →
   `ui.Dialog` подтверждения (необратимо) → `ui.Call` → `refresh_panels=["slack_scheduled"]`.
6. Кнопка "Запланировать сообщение" (из Channel Feed или отдельного раздела) → Form
   overlay: Select канала, DateTimePicker времени, TextArea текста → submit →
   `refresh_panels=["slack_scheduled"]`.
7. "App settings" → Accordion: Connections (rotate/disconnect), Default Channel,
   Notification Preferences (Toggle-группа).

## 3. Конкретные экраны (screens)

### Screen: Channel Feed (`slack_feed`, default)
- Header: `# channel-name` + participant count.
- List сообщений (author avatar via `ui.Avatar`, text, timestamp) — хронологический
  порядок, без карточной рамки на каждом сообщении.
- Внизу: TextArea "Сообщение" (label обязателен, placeholder "Написать в #channel-name")
  + FileUpload иконка + Button "Отправить".

### Screen: Search (`slack_search`)
- SearchInput "Поиск" (placeholder "Найти сообщение или канал") вверху.
- DataTable результатов: channel, snippet сообщения, автор, дата — row-click → Channel
  Feed с подсветкой сообщения.

### Screen: Scheduled Messages (`slack_scheduled`)
- DataTable: channel, message preview, send_at, Button "Отменить" в последней колонке.
- Button "Запланировать новое" вверху → Form overlay.

### Screen: App settings (`slack_settings`)
- Accordion "Подключение": workspace, Rotate token/Disconnect (Dialog-подтверждение).
- Accordion "Канал по умолчанию": Select с лейблом "Канал для быстрых сообщений".
- Accordion "Уведомления": Toggle-группа (упоминания, DM, ключевые слова).
