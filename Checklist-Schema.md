Checklists are provided by XML files located in `./Data/Checklists`. All XML files in this directory will be loaded as checklists.

## Root nodes
```Xml
﻿<ChecklistGroup xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
	<Checklists>
		<Checklist Name="PRELIMINARY COCKPIT PREP">
			<Items>
```

### `ChecklistGroup`
Optionally allows you to define multiple checklists in one file.

A file may one checklist, with `Checklist` as the root node, or may be a `ChecklistGroup` to compound multiple checklists into one file.

### `Checklists`
Member of `ChecklistGroup` containing one or more checklists.

### `Checklist`
Defines a checklists.

#### Attributes :
 - Name : Determines the display name of the checklist.

### `Items`
Member of `Checklist` that contains one or more checklist items.

# Checklist Item Schema

Currently, there are two main types of checklist item. More may be added.

```Xml
<StateMonitorChecklistItem Name="PACK 2" Action="ON" VariableName="A32NX_OVHD_COND_PACK_2_PB_IS_ON" RequiredValue="1"/>
<InformationalChecklistItem Name="INT LIGHTS" Action="AS RQRD" />
```

### Base Checklist item
All checklist items have these properties.
 - Name : The display name of the checklist item. Typically the leftmost text on a real checklist. i.e `BAT 1` from `BAT 1.......ON`

 - Action : The action the pilot should perform. i.e `ON` from `BAT 1.......ON`

### `StateMonitorChecklistItem`
This type of checklist item monitors the state of a variable in the simulator and automatically checks itself off of the checklist as completed when the associated variables' value matches the criteria value.

### Monitoring a local variable (`LVar`)
LVar's are lovely little things in flight sim, they are essentially named variables that we, as an external entity, can ask for the value of by name.

For example, this checklist item below requires that air conditioning pack 1 is turned on.

```Xml
<StateMonitorChecklistItem Name="PACK 1" Action="ON" VariableName="A32NX_OVHD_COND_PACK_1_PB_IS_ON" RequiredValue="1"/>
```

It asserts this by defining the `LVar` that should be monitored as `32NX_OVHD_COND_PACK_1_PB_IS_ON`, and permitting itself to be automatically checked when it's value is `1`.

### Latching
This works great for switches, but there are two problems :
1) Push buttons.

Push buttons will temporarily meet the criteria to check the checklist item off, but when the button is released the criteria will no longer be met - unchecking the checklist item again.

2) Conflicting checklist items
Say item 1 on an engine start checklist is to ensure the engine master switch is off :

```
ENGINE MASTER.......OFF
...
```

This item gets completed, the checklist continues, and nearing the engine start a second checklist item, let's say item 10, requires the engine master to be turned on.

```
ENGINE MASTER.......OFF
...
ENGINE MASTER.......ON
```

Switching engine master on would uncheck checklist item 1, as it's condition is no longer met. These two checklist items conflict, in that they both require the switch to be in a different state at the same time.

The solution to this is `Latching="true"`. Adding this attribute to a checklist item ensures that once it's condition has been met and the item checked, the item cannot become unchecked without restarting the checklist.

### `DataOffset`s
Not all values are as lucky, like LVar's. Some variables are not explicitly labeled in such a way that we can read them by asking for the value by name. Instead, we must dig into the memory heap, and request a certain number of bytes from a specific address, called an offset. These offset values tend to be available online.

For example, this line creates a checklist item that monitors A320's engine mode selector switch position using it's data offset.

```
<StateMonitorChecklistItem Name="ENG MODE SEL" Action="NORM" VariableName="TURB ENG IGNITION SWITCH EX1:1" DataOffset="0x66CA" RequiredValue="1"/>
```

### `InformationalChecklistItem`

Informational checklist items are uncheckable checklist items that are for information only. They hold only the checklist item attributes, Name and Action.

These appear in white and are skipped automatically. These can be used for subtitles, information, IF's, or for checklist items where there are no variables available to monitor - or cannot yet be monitored using this tool.