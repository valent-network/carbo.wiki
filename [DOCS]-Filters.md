We use Filters to select set of Ads we are interested in. To achieve this, we assign specific `AdOptions` to each Ad which we then use to filter ads. The reason why the implementation is so complex is because originally ads have option types coming from 3rd-party services thus they can have different format and we have to normalize them on our side. And we also have to search by those values. Current consumer of this implementation is `FilterAds` class. Outdated and deprecated consumer is `EffectiveAds`.

# Category
Every Ad is required to be associated with exactly one Category.
### Example
Ad is of Category Vehicle

# AdOptionType
Every Category may have multiple AdOptionTypes. AdOptionType can only belong to one Category.
AdOptionType can have multiple `FilterableValue` records.
AdOptionType can have multiple `FilterableValueGroup` records.
AdOptionType has position column that can be used for sorting on client side. ActiveAdmin implements sorting from Category index page.
### Example
* Vehicle Category has option types: `Production Year`, `Maker` and `Model`.
* Option type `Production Year` has `FilterableValue` records: `2023`, `2022`, ...
* Option type `Gearbox` has `FilterableValuesGroup` records: `Manual` and `Automatic`

# FilterableValuesGroup
Why do we need `FilterableValuesGroup` ? Because our ads raw values for options may have different aliases (for different reasons). And we want to have normalized presentation of those values. `FilterableValuesGroup` records have `position` column in order to manage their display order on client. ActiveAdmin `AdOptionType` index page has a sortable column to manage those positions conveniently. Translations are also managed per group. Group has many filterable values
### Example
* `FilterableValuesGroup` `Automatic` (of option type `Gearbox`) has `FilterableValue` records: `S-Tronic`, `Tiptronic`

# FilterableValue
This model represents raw values persisted in ads child model `AdExtra`. It is easy to see which actual values exist in Ads but not presented yet as a `FilterableValue`. This concept is mostly used to make it easy to deal with new values coming from 3rd-party services with manual mapping to Groups.
### Example
* FilterableValue with `name=S-Tronic` belongs to Group `Automatic`

