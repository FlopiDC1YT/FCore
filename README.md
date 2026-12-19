# FCore

**FCore** - много функциональный плагин для Minecraft-серверов (Paper/Spigot). Он включает в себя Автосообщения(automessages), Некоторую информацию в F3(brand), Сообщения в Босс-бар(bossbar), Интеграции к некоторым плагинам(integrations), Система привилегий(privileges), Кастомные команды(commands), Стенды(stands), Стикеры(stikers).

**Структура плагина:**

FCore
├── config.yml # Основной конфиг
├── lang/
│ ├── ru.yml # Русский язык
│ └── en.yml # Английский язык
├── privileges/
│ └── privileges.yml # Привилегии
├── integrations/
│ └── integrations.yml # Интеграции с плагинами
├── brand/
│ └── brand.yml # Информация в F3
├── automessages/
│ └── automessages.yml # Автосообщения в чат
├── bossbar/
│ └── bossbar.yml # Автосообщения в BossBar
├── commands/
│ ├── fcore.yml # /fcore
│ ├── gmallow.yml # /gmallow
│ ├── servertp.yml # /servertp
│ ├── jump.yml # /jump
│ ├── hub.yml # /hub
│ ├── check.yml # /check
│ ├── arror.yml # /arror
│ ├── stand.yml # /stand
│ ├── prefix.yml # /prefix
│ ├── stiker.yml # /stiker
│ └── custom/
│ └── example.yml # Пример кастомной команды
├── stands/
│ ├── stands.yml # Список стендов
│ ├── models/ # Структура (частицы) стендов
│ └── moon.yml # Стенд в виде луны
│ └── pentagram.yml # Стенд в виде пентаграмы
│ └── raiden.yml # Стенд в виде стенда Райден (Genshin Impact)[https://genshin.hoyoverse.com]
└── stickers/
└── roblox.yml # Стикер Roblox (Работает неккоректно!)

**Статус серверов и онлайн:**

| Плейсхолдеры |  |
| :--- | :--- |
| **%fcore_online_<сервер>%** | Реальный онлайн сервера |
| **%fcore_online_fake_<сервер>%** | Фейковый онлайн, зависит от значения в конфиге |
| **%fcore_online_max_<сервер>%** | Сколько игроков может быть на данном сервере |
| **%fcore_status%** | Статус того сервера на котором стоит |
| **%fcore_status_<сервер>%** | Статус сервера по названию |
| **%fcore_status_all%** | Статус всех серверов |

Сами статусы: &aРаботае, &6Тех. Работы, &bРестарт, &cВыключен.

**Показания сервера:**

| Плейсхолдеры |  |
| :--- | :--- |
| **%fcore_tps_1m_<сервер>% / %fcore_tps_5m_<сервер>% / %fcore_tps_15m_<сервер>%** | Состояние сервера |
| **%fcore_cpu_1m_<сервер>% / %fcore_cpu_5m_<сервер>% / %fcore_cpu_15m_<сервер>%** | Нагруженность процесора |
| **%fcore_ram_min_<сервер>% / %fcore_ram_max_<сервер>%** | Нагруженность сервера min - на данный момент, max - максимальная нагрузка |

**Команды для FCore:**

| Команда |  |
| :--- | :--- |
| **/fcore reload** | Перезагрузить плагин |
| **/fcore integrations** | Статус интеграций плагинов |
| **/fcore maintenance** | Включить/Выключить режим Тех. Работ |
| **/fcore restart** | Пометить сервер как Перезагружающийся |
