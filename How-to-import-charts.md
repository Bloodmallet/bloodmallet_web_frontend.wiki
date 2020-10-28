Welcome! 
And let me tell you right away, that I'm excited to greet you here. I love this feature and welcome any feedback about it.

## Requirements

- Highcharts license on your end (if your website is a commercial one)
- include Highcharts script before this script (see Minimal example)
- add the attribute `data-bloodmallet="chart"` **OR** the css class `bloodmallet_chart` to a `<div>` of your choice (see Scheme for more information)

A link back to bloodmallet.com is not required but **highly appreciated**. You can also check out these options to support this project:
- [Patreon](https://www.patreon.com/bloodmallet) 
- [PayPal](https://www.paypal.me/bloodmallet)

## Warning
There are two different importers now. One for the current live data you find at [bloodmallet.com](https://bloodmallet.com) and another one for legacy information regarding Battle for Azeroth at [bfa.bloodmallet.com](https://bfa.bloodmallet.com). Therefore your script import determines what data you get. `js/bloodmallet_chart_import.min.js` as path stays identical.

#### Live
```html
<script src="https://bloodmallet.com/js/bloodmallet_chart_import.min.js"></script>
```

#### Battle for Azeroth (BfA)
```html
<script src="https://bfa.bloodmallet.com/js/bloodmallet_chart_import.min.js"></script>
```

## Minimal example
Creates a patchwerk trinkets chart with data for elemental shamans.
```html
<div 
  id="unique-id-1" 
  data-bloodmallet="chart"
  data-wow-class="shaman" 
  data-wow-spec="elemental"
>Loading...</div>

<script src="https://code.highcharts.com/highcharts.js"></script>
<script src="https://bloodmallet.com/js/bloodmallet_chart_import.min.js"></script>
```

![Minimal Example image](https://user-images.githubusercontent.com/9075987/44001839-8c898cfa-9e39-11e8-8bff-1e42c7a5f047.png)

## Maximal example
Creates an identical chart to the minimal example above.
```html
<div 
  id="unique-id-2" 
  class="bloodmallet_chart" 
  data-wow-class="shaman" 
  data-wow-spec="elemental" 
  data-chart-engine="highcharts"
  data-tooltip-engine="wowhead"
  data-type="trinkets"
  data-azerite-tier="all"
  data-fight-style="patchwerk"
  data-entries="7"
  data-background-color="#343a40" 
  data-font-color="#f8f9fa" 
  data-axis-color="#828282"
  data-language="en"
>Loading...</div>

<script src="https://code.highcharts.com/highcharts.js"></script>
<script src="https://bloodmallet.com/js/bloodmallet_chart_import.min.js"></script>
```


## Scheme

### Required: data-bloodmallet="chart" **OR** css class="bloodmallet_chart" 
> You NEED to add either of the two. The importer looks for these and if neither can be found, no chart is added.

### Required: data-wow-class="[wow_class]"
> Valid input is any World of Warcraft Class name written in lower case and with underscores instead of spaces.

Examples for [wow_class]:
- death_knight
- hunter
- priest

### Required: data-wow-spec="[wow_spec]"
> Valid input is any World of Warcraft Spec name written in lower case and with underscores instead of spaces. (Pay attention to the correct wow_class and wow_spec combination.)

Examples for [wow_spec]:
- blood
- beast_mastery
- shadow

---

### Optional: data-chart-engine="[chart_engine]"
> Chart lib you want to use to render the chart.

Valid input for [chart_engine]:
- highcharts - **default** (latest release version)
- highcharts_old (~4.1)

### Optional: data-tooltip-engine="[tooltip_engine]"
> Determines how the links of items and spell are generated.

Valid input for [tooltip_engine]:
- wowhead - **default**
- wowdb
- none (plain text)

### Optional: data-type="[data_type]"
> Determines what data is loaded and therefore shown in the chart.

Valid input for [data_type]:
- trinkets - **default**
- races
- conduits
- legendaries
- secondary_distributions
- soul_binds
- azerite_items_chest (BfA only)
- azerite_items_head (BfA only)
- azerite_items_shoulders (BfA only)
- azerite_traits_itemlevel (BfA only) - different itemlevels, same number of traits (one)
- azerite_traits_stacking (BfA only) - same itemlevels (raid mythic itemlevel), different number of traits
- essences (BfA only)
- essence_combinations (BfA only)
- corruptions (BfA only)

### Optional: data-azerite-tier="[tier]" (BfA only)
> Determines which azerite tiers will be shown for `azerite_traits_itemlevel` and `azerite_traits_stacking`.

Valid input for [tier]:
- all - **default** hows all traits in one chart
- 3 - tier 3 (outer ring) traits only (to ensure backwards compatibility "1" will be preserved and handled like "3")
- 2 - tier 2 (next to outer ring) traits only

### Optional: data-fight-style="[fight_style]"
> SimulationCraft fight style used for the data generation and therefore for the chart.

Valid input for [fight_style]:
- patchwerk - **default**
- hecticaddcleave

### Optional: data-entries="[number]"
> Determines the number of entries in the chart. 

Default: 7

### Optional: data-background-color="[color]"
> Background color of the chart and its elements

Default: #343a40

Examples for [color]:
- brown
- #eee
- #a3a3a3

### Optional: data-font-color="[color]"
> Font color of most of the elements

Default: #f8f9fa

Examples for [color]:
- brown
- #eee
- #a3a3a3

### Optional: data-axis-color="[color]"
> Axis color and axis description color

Default: #828282

Examples for [color]:
- brown
- #eee
- #a3a3a3


### Optional: data-language="[language]"
> Set the language of the data names/links. The Title and Legend of the chart are currently not translated.

Valid input for [language]:
- cn - Chinese
- de - German
- en - English **default**
- es - Spanish
- fr - French
- it - Italian
- ko - Korean
- pt - Portuguese
- ru - Russian

### Optional: data-filter-[filter]="[value];[value]"
> Presents a blacklist (opt-out) filter. Whatever you add to this selected filter will **NOT** be in the chart.

Valid input for [filter]:
- essence-types (BfA only)
    - combined - will remove the major and minor combined values
    - minor - will remove the minor only values

### Optional: data-corruption-representation="[representation]" (BfA only)
> Determines in which way corruptions are presented in the chart.

Valid input for [representation]:
- dps - **default** - stacked chart
- dps/rating - each corruption and rank has its own bar; dps divided by corruption rating of the corruption


## React Component Example (no longer supported. If you're interested, please contact me)
Make sure to have the required scripts already loaded (highcharts and bloodmallet_chart_import).

```ts
import React, { Component } from 'react';

class BloodmalletChart extends Component {

    componentDidMount() {
        // bloodmallet_chart_import() is provided by the bloodmallet_chart_import script
        window.bloodmallet_chart_import();
    }

    render() {
        return (
            <div 
            id="unique-id-1" 
            data-bloodmallet="chart"
            data-wow-class="shaman" 
            data-wow-spec="elemental"
            >Loading...</div>
        )
    }
}

export default BloodmalletChart
```
Example was provided by `KryoUS#7947` (Discord). Thank you very much!

If you have examples for Angular and Vue, let me know. I'll gladly add them.

## Getting data from bloodmallet.com
~~All data is public. You can always get it for free from `bfa.bloodmallet.com/json/[data_type]/[file_name].json` or fork this repository. If you have special ideas or suggestions, contact me.~~ Due to backend changes made around the time of Shadowlands prepatch, data is from now on available via the importer only. Please reach out if you miss some chart types. We can and should work together to enable them.