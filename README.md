# DateTime

> **Important:** This documentation was created using AI. The module's code
> itself was not created by AI.

A reusable date resource for **Godot 4.8 or higher**. `DateTime` stores a
day, month, and year, and provides date arithmetic, calendar data, ISO week
helpers, and date/time formatting.

## Start here

Keep the complete `DateTime` folder in the project at
`res://modules/DateTime/`. The `DateTime` class is registered with `class_name`,
so it can be created directly without an autoload or scene setup:

```gdscript
var date: DateTime = DateTime.new(6, 8, 2024)
print(date.format_date(2, 3, 4, " ")) # 06 Aug 2024
```

The constructor arguments are day, month, then year. A zero argument uses the
matching part of today's system date. See [getting started](.docs/getting-started.md)
for setup and resource examples.

## Guides

| Guide | Contents |
| --- | --- |
| [Documentation map](.docs/index.md) | Guide list and suggested reading order |
| [Getting started](.docs/getting-started.md) | Installation, construction, properties, and change signals |
| [Scripting reference](.docs/scripting.md) | Instance API, date arithmetic, and static helpers |
| [Formatting](.docs/formatting.md) | Date formats, system date/time formats, and compact stamps |
| [Calendars and week numbers](.docs/calendars-and-weeks.md) | Calendar cells, weekdays, leap years, and ISO weeks |
| [Troubleshooting](.docs/troubleshooting.md) | Date bounds, field updates, and system-time behavior |

`DateTime` is a `Resource`, supports only English date names, and accepts years
from 1000 through 9999. It stores a date only. Helpers that read the system
date/time use system values and do not store timezone information.
