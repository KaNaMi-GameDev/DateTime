# Getting started

[Documentation map](index.md) | [Next: Scripting reference](scripting.md)

## Add DateTime to a project

Place the whole folder at `res://modules/DateTime/`, including
`date_time.gd.uid` and `resources/icons/date_time.svg`. Godot registers the
`DateTime` class from its `class_name` declaration. It does not need an
autoload, plugin, scene, or other module.

## Create and use a date

The constructor takes `(day, month, year)`. Each omitted or zero argument is
filled from the same component of the local system date:

```gdscript
extends Node

func _ready() -> void:
	var today: DateTime = DateTime.new()
	var launch_date: DateTime = DateTime.new(6, 8, 2024)

	print(today)
	print(launch_date.format_date(2, 3, 4, " "))
```

The resource also works as an exported property or a resource loaded from a
`.tres` file:

```gdscript
@export var selected_date: DateTime = DateTime.new()
```

`DateTime.new()` initializes to today's local date. `DateTime.new(6)` uses day
6, but takes the current month and year. The fields are `day`, `month`, and
`year`; see [troubleshooting](troubleshooting.md#updating-the-date-fields)
before assigning several fields to an existing instance.

## React to changes

`DateTime` inherits `Resource.changed`. The `day`, `month`, and `year` setters
and the provided date-mutating methods emit this signal:

```gdscript
var date: DateTime = DateTime.new()

func _ready() -> void:
	date.changed.connect(_on_date_changed)
	date.increment_day(true)

func _on_date_changed() -> void:
	print("Date is now ", date)
```

The signal has no arguments. Read the fields or call `to_dict()` in the
callback to get the current value.
