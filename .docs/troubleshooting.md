# Troubleshooting

[Documentation map](index.md)

## Updating the date fields

Each property setter clamps its own value. Assigning `month` clamps it to
1–12, and assigning `year` clamps it to 1000–9999. Assigning `day` clamps it
against the month and year that are set at that moment. Changing the month or
year does not automatically clamp the existing day.

When updating multiple fields, assign month and year first, then assign day so
the day setter can clamp against the final month/year:

```gdscript
var date: DateTime = DateTime.new()

date.year = 2024
date.month = 2
date.day = date.day
```

`set_today()` assigns day before month and year. If the current month causes
that day assignment to clamp, the final resource may not match the system date;
use the assignment order above when you need to replace all three fields.

The constructor is `(day, month, year)`, and its setters run in that order. If
the supplied day is invalid for the supplied month, create the resource and
then assign year, month, and day in that order to normalize it.

`increment_month()` moves the month and year but leaves the day as-is. If the
new month is shorter, explicitly reassign `day` to clamp it. `increment_day()`
handles normal month and year rollover for valid dates.

## Date names and locale

Only `Language.EN` is defined. `month_name_to_number()` trims whitespace and
ignores case for English month names; it returns 0 if no month matches.

## System time and timestamps

The resource stores only a date. `get_today_dict()` defaults to the local
system date and accepts `utc = true` for UTC. Static system formatters and
`stamp()` use local system values by default. Timestamps contain no timezone
information.

For `format_system_date()`, weekday tokens `ddd` and `dddd` use the day-of-month
as an index into weekday names. This is only valid for day values 1–7. Use
`DateTime.format_day()` for weekday names from a `DateTime` instance.

## Supported years

`MIN_YEAR` and `MAX_YEAR` are 1000 and 9999. Property setters and the clamp
helpers constrain values to this range; calculations that accept explicit
date arguments clamp those inputs before using them.
