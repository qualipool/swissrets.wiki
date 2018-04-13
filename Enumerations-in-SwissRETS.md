To avoid creating an overcomplex XML by defining hundreds of elements, SwissRETS ops to use certain enumeration groups to simplify the export/import process.

However, these definitions need to be listed and explained in more detail outside of the realm of the xsd, to make clear what these Settings actually mean and which `slug`s can be parsed.

## Categories

Categories should answer the question _«How is this listing built?»_ or _«What structure does it have?»_. This should not be confused with utilities.

[Term list & Translations](https://casasoft.ch/swissrets/#/enums/categories)

## Utilities

Utilities represent the possible utilization of a property. It should answer questions such as:

*  Can I live here? (residential)
*  Is it to perform services? (commercial)
*  Can I grow crops there? (agricultural)

[Term list & Translations](https://casasoft.ch/swissrets/#/enums/utilities)

## Features

Features are boolean type values that simply imply if a propery `has-` `is-` or is `on-` something.

[Term list & Translations](https://casasoft.ch/swissrets/#/enums/features)

## Numeric Values

Numeric values is a collection of data points that can be represented as float or integer values.

Every `slug` has a imlicit `unit` such as `m²` or `Kg` associated to it, unless it represents a simple count, at which point it does not have a `unit`. These almost always correspond with SI entities.

[Term list & Translations](https://casasoft.ch/swissrets/#/enums/numvals)