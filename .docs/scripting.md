# Scripting reference

[Documentation map](index.md) | [Next: Formatting](formatting.md)

`DateTime` is a `Resource` with a `class_name`, so scripts can use the class
without loading a scene or adding an autoload.

## Properties and construction

| Member | Behavior |
| --- | --- |
| `language: Language` | Date-name language; currently only `Language.EN` is available |
| `day: int` | Day of month; assigning it clamps against the current month and year |
| `month: int` | Clamped to 1–12 |
| `year: int` | Clamped to `MIN_YEAR`–`MAX_YEAR` (1000–9999) |
| `_init(d: int = 0, m: int = 0, y: int = 0)` | Zero components come from today's local system date |
| `_to_string() -> String` | Formats the date as padded day, full month name, and full year |

See [troubleshooting](troubleshooting.md#updating-the-date-fields) for the
order to use when changing several fields.

## Date arithmetic

| Method | Behavior |
| --- | --- |
| `increment_day(mode: bool, max_iteration: int = 1)` | Moves forward when `mode` is true and backward when false; rolls across month/year boundaries |
| `increment_month(mode: bool, max_iteration: int = 1)` | Moves months in the selected direction and rolls across year boundaries |
| `increment_year(mode: bool, max_iteration: int = 1)` | Adds or subtracts the requested number of years |
| `set_today()` | Assigns fields from today's local system date; see [troubleshooting](troubleshooting.md#updating-the-date-fields) |
| `clamp_day(d = day, m = month, y = year) -> int` | Clamps a day to the valid day range for the supplied month and year |
| `clamp_month(m = month) -> int` | Clamps a month to 1–12 |
| `clamp_year(y = year) -> int` | Clamps a year to 1000–9999 |

For `increment_day` and `increment_month`, `max_iteration` is the number of
steps. `increment_month` does not adjust `day` when the new month is shorter.

## Date and calendar queries

| Method | Result |
| --- | --- |
| `get_days_in_month(m = month, y = year) -> int` | Number of days in the clamped month, including leap-year February |
| `get_weekday(d = day, m = month, y = year) -> int` | Monday-first weekday index from 0 to 6; inputs are clamped for calculation |
| `get_last_week_day_of_year(y = year) -> int` | Monday-first index of January 1 in the following year |
| `get_number_of_weeks_of_year(y = year) -> int` | ISO week count for the clamped year (52 or 53) |
| `get_iso_day_of_year(d = day, m = month, y = year) -> int` | ISO day-of-year number |
| `get_iso_week_number(d = day, m = month, y = year) -> int` | ISO week number, including dates assigned to a neighboring ISO year |
| `get_calendar_dict(m = month, y = year) -> Dictionary[int, Dictionary]` | Calendar slots with `day`, `row`, `week`, and `weekday` fields; padding slots are empty dictionaries |
| `get_calendar_array2d(m = month, y = year) -> Array` | Rows of zero-padded day strings with blank strings for padding slots |
| `print_calendar(m = month, y = year)` | Prints a text calendar to the output panel |

Read [calendars and week numbers](calendars-and-weeks.md) for the index
conventions and calendar cell shape.

## Conversion and instance formatting

| Method | Result |
| --- | --- |
| `to_dict() -> Dictionary[String, int]` | Current `day`, `month`, and `year` fields |
| `get_today_dict(utc: bool = false) -> Dictionary[String, int]` | System date fields; local date by default or UTC date when requested |
| `format_day(format = 0, d = day, m = month, y = year) -> String` | Formats a numeric day or weekday name |
| `format_month(format = 0, m = month) -> String` | Formats a numeric month or month name |
| `format_year(format = 0, y = year) -> String` | Two-digit year for formats below 4; full year otherwise |
| `format_date(format_d = 0, format_m = 0, format_y = 0, delimiter = "-") -> String` | Joins the selected day, month, and year fields |
| `join_formats(formatted_strings, delimiter = "-") -> String` | Joins a `PackedStringArray` with the delimiter |

The date formatters and their exact format values are listed in
[Formatting](formatting.md).

## Static helpers

| Method | Behavior |
| --- | --- |
| `month_name_to_number(month_name, language_param = Language.EN) -> int` | Finds an English month name, ignoring edge whitespace and case; returns 0 when not found |
| `get_date_names(language_flag, name_type_flag) -> Array[String]` | Returns short or long English weekday/month names |
| `format_system_date(...) -> String` | Formats a supplied date dictionary or the system date |
| `format_system_time(...) -> String` | Formats a supplied time dictionary or the system time |
| `format_system_datetime(...) -> String` | Combines system/custom date and time formatting |
| `format_system_datetime_stamp(...) -> String` | Splits a compact timestamp and formats it as date and time |
| `stamp(separator = "") -> String` | Creates a compact timestamp from local system date and time |
| `destamp(datetime_stamp, ...) -> String` | Inserts date, time, and between-part separators into a compact timestamp |
| `split_system_stamp(datetime_stamp) -> Dictionary[String, int]` | Reads the first 14 characters as year, month, day, hour, minute, and second |

Static format options and timestamp examples are covered in
[Formatting](formatting.md).
