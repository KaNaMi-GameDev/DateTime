# Formatting

[Documentation map](index.md) | [Next: Calendars and week numbers](calendars-and-weeks.md)

## Formatting a DateTime resource

`format_date()` includes only fields whose format argument is greater than
zero. The argument order is day, month, year, then delimiter:

```gdscript
var date: DateTime = DateTime.new(6, 8, 2024)
print(date.format_date(2, 3, 4, " ")) # 06 Aug 2024
print(date.format_date(1, 0, 4, "/")) # 6/2024
```

| Method | Format value | Output |
| --- | --- | --- |
| `format_day()` | 0 or other | Full weekday name |
| `format_day()` | 1 | Unpadded day number |
| `format_day()` | 2 | Two-digit day number |
| `format_day()` | 3 | First two letters of the weekday name |
| `format_day()` | 4 | First three letters of the weekday name |
| `format_month()` | 0 or other | Full month name |
| `format_month()` | 1 | Unpadded month number |
| `format_month()` | 2 | Two-digit month number |
| `format_month()` | 3 | First three letters of the month name |
| `format_year()` | 0–3 | Last two digits of the year |
| `format_year()` | 4 or higher | Full year |

`format_day(0)` returns a weekday name, while `format_date(0, ...)` skips the
day field. Only English names are currently defined.

## Formatting system values

Static system formatters use lowercase token letters; tokens can be repeated to
set width. Pass separators as separate arguments instead of writing punctuation
inside the format string:

```gdscript
var date_text: String = DateTime.format_system_date("yyyymmdd", {}, "-")
var time_text: String = DateTime.format_system_time("hhmmss", {}, ":")

var datetime_text: String = DateTime.format_system_datetime(
	"yyyymmdd",
	"hhmmss",
	{},
	"-",
	":",
	" "
	)
```

Date tokens are `d`, `m`, and `y`; time tokens are `h`, `m`, and `s`. For dates,
one `d` or `m` is unpadded numeric output and two is zero-padded. Three `d`
characters select a short weekday name, four or more select a long weekday
name, and three or more `m` characters select a short month name. One to three
`y` characters return the last two year digits; four or more return the full
year. For times, one token is unpadded and two or more are zero-padded. Date
and time components are emitted in the order their token first appears.

For `format_system_date()`, `ddd` and `dddd` currently select weekday names by
using the day-of-month as the weekday-name index. That only works for day values
1–7; use the resource's `format_day()` for reliable weekday formatting.

An optional custom dictionary supplies the system values instead. Date fields
are `day`, `month`, and `year`; time fields are `hour`, `minute`, and `second`.
When a custom dictionary is empty, the relevant current system values are used.
These helpers use local system time/date by default; they do not convert a date
between timezones.

## Compact timestamps

`stamp(separator)` reads the local system date/time and joins year, month, day,
hour, minute, and second. With the default empty separator, it returns a
14-character `YYYYMMDDhhmmss` string. `split_system_stamp()` returns those six
integer fields; strings shorter than 14 characters return an empty dictionary.
`destamp()` inserts separators into a compact timestamp, and
`format_system_datetime_stamp()` splits and formats one in a single call:

```gdscript
var timestamp: String = "20241225091500"
var readable: String = DateTime.format_system_datetime_stamp(
	timestamp,
	"yyyymmdd",
	"hhmmss"
	)
print(readable) # 2024-12-25 09:15:00
```

`split_system_stamp()` and `format_system_datetime_stamp()` require at least
14 characters; shorter inputs return an empty dictionary or string. `destamp()`
leaves shorter inputs unchanged. These helpers read or interpret the first 14
digits and do not carry a timezone or an offset.
