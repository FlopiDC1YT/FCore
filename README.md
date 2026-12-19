# FCore

**FCore** - много функциональный плагин для Minecraft-серверов (Paper/Spigot). Он включает в себя Автосообщения(automessages), Некоторую информацию в F3(brand), Сообщения в Босс-бар(bossbar), Интеграции к некоторым плагинам(integrations), Система привилегий(privileges), Кастомные команды(commands), Стенды(stands), Стикеры(stikers).

**Структура плагина:**

plugins/FCore/
├── config.yml                  # Основной конфиг\n
├── lang/\n
│   ├── ru.yml                  # Русский язык\n
│   └── en.yml                  # Английский язык\n
├── privileges/
│   └── privileges.yml          # Привилегии FCase
├── integrations/
│   └── integrations.yml        # Интеграции с плагинами
├── brand/
│   └── brand.yml               # F3 Brand
├── automessages/
│   └── automessages.yml        # Автосообщения в чат
├── bossbar/
│   └── bossbar.yml             # Автосообщения в BossBar
├── commands/
│   ├── fcore.yml               # /fcore
│   ├── gmallоw.yml             # /gmallow
│   ├── servertp.yml            # /servertp
│   ├── jump.yml                # /jump
│   ├── hub.yml                 # /hub
│   ├── check.yml               # /check
│   ├── arror.yml               # /arror
│   ├── stand.yml               # /stand
│   ├── prefix.yml              # /prefix
│   ├── stiker.yml              # /stiker
│   └── custom/
│       └── example.yml         # Пример кастомной команды
├── stands/
│   ├── stands.yml              # Список стендов
│   └── models/                 # Структура (частицы) стендов
└── stickers/
    └── roblox.yml              # Стикер Roblox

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
