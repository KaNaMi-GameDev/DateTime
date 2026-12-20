# Calendars and week numbers

[Documentation map](index.md) | [Next: Troubleshooting](troubleshooting.md)

## Weekday indices

`get_weekday()` returns a zero-based index with Monday at 0 and Sunday at 6.
This order matches the arrays returned by `get_date_names()`:

```gdscript
var date: DateTime = DateTime.new(6, 8, 2024)
var weekday_index: int = date.get_weekday()
var weekday_name: String = DateTime.get_date_names(
	DateTime.Language.EN,
	DateTime.DateNameType.DAYS_LONG
	)[weekday_index]
```

The `DateNameType` options are `DAYS_SHORT`, `DAYS_LONG`, `MONTHS_SHORT`, and
`MONTHS_LONG`. Short weekdays are three-letter names; short months are also
three-letter names.

## Calendar data

`get_calendar_dict(month, year)` returns integer keys for the 42 calendar
slots. Slots outside the selected month contain empty dictionaries. Populated
slots contain:

| Key | Meaning |
| --- | --- |
| `day` | Day number within the month |
| `row` | Zero-based calendar row |
| `week` | ISO week number for that date |
| `weekday` | Monday-first weekday index from 0 to 6 |

`get_calendar_array2d()` returns display rows with two-digit day strings and
`"  "` padding cells. Use the dictionary when the UI needs week or weekday
metadata. `print_calendar()` writes a text representation to the output panel;
its header and `Today` line use the resource's current fields even when you
pass another month or year.

## Leap years and ISO weeks

`get_days_in_month()` applies the Gregorian leap-year rule: a year divisible
by 4 is a leap year unless it is divisible by 100, except years divisible by
400 are leap years. The supported year range is 1000 through 9999.

`get_iso_day_of_year()` returns the date's one-based ordinal day. ISO week
numbers start on Monday; week 1 is the week containing that year's first
Thursday. A date near the start or end of a calendar year can belong to the
previous or next ISO week year, so `get_iso_week_number()` may return the
neighboring year's week number. `get_number_of_weeks_of_year()` returns 52 or
53. Despite its name, `get_last_week_day_of_year()` returns the Monday-first
weekday index of January 1 in the following year; it is used internally by the
ISO week calculations.
