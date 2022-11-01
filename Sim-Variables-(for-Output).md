## SimConnect (MSFS2020)
<img width="470" alt="image" src="https://user-images.githubusercontent.com/26009570/199273459-e8090369-10e0-4d9f-8ee6-1aed33bd7379.png">

## MobiFlight Variable
<img width="470" alt="image" src="https://user-images.githubusercontent.com/26009570/199273539-2726ba5f-0aa7-4ec7-84e1-956a8a3daba2.png">

You can access the current value of a MobiFlight variable and reference it with $ throughout the rest of the configuration settings, e.g. transform, compare, interpolation, etc. 

### Settings
* Type - Number or String. Number interprets value for variable as number; String interprets value for variable as String.
* Name - The name of the variable. There are no restriction or conventions. Names are case-senstive, e.g. "myVar" is not the same as "MYVAR" or "myvar"

## FSUIPC Offset
<img width="470" alt="image" src="https://user-images.githubusercontent.com/26009570/199273610-27a01ca6-81d1-4afe-9fe0-ac9963ba2715.png">

## X-Plane
<img width="470" alt="image" src="https://user-images.githubusercontent.com/26009570/199273940-14a4b0b2-d6fa-487b-a420-ccf75d93dda7.png">

Use the Filter Presets List to look up the desired preset from the list of presets that come with MobiFlight. In `Select Preset`select a preset from the list, or define your own DataRef.

### Settings
`Filter Presets List` - the following filter options are available:
* Vendor - the vendor of the aircraft, for generic X-Plane presets this is *Laminar Research*
* Aircraft - the specific aircraft of interest, for generic X-Plane presets this is *Generic*
* System - the specific system, e.g. Autopilot, Engines, G1000
* Search - a text field to filter by your provided text. MobiFlight will filter all presets that match the text in any of their properties, e.g. DataRef path, category and / or description

`Select Preset` - the following options are available:
* Select Preset - pick the desired preset from the list of filtered presets (see, `Filter Presets List`)
* Description - additional information that describes the preset in more detail
* Show Preset Code - displays or hides the text box that contains the actual DataRef identifier, e.g. `sim/aircraft/controls/acf_ail1_crat`
  Use this option to define your own custom DataRef, in case it is not available as preset.
  Use the `+`-button to expand the DataRef text box.

