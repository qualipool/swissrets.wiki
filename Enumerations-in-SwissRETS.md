To avoid creating an overcomplex XML by defining hundrets of elements, SwissRETS ops to use certain enumeration groups to simplify the export/import process.

However, these deffinitions need to be listen and explained in more detail outside of the realm of the xsd, to make clear what these Settings actualy mean and which <var>slug</var>s can be parsed.

## Categories

Categories should answer the question _«How is this listing built?»_ or _«What structure does it have?»_. This should not be confused with utilities.

## Utilities

Utilities represent the possible utilisation of a property. It should answer questions such as:

*  can i live here? (residential)
*  is it to perform services? (commercial)
*  or kann I grow crops there? (agricultural)

## Features

Features are boolean type values that simply imply if a propery <var>has-</var> or <var>is-</var> or is <var>on-</var> something.

## Numeric Values

Numeric Values is a collection of data points that can be represented as float or integer values.

Every <var>slug</var> has a imlicit <var>unit</var> such as <var>m²</var> or <var>Kg</var> assisiated to it, unless it represents a simple count, at which point it does not have a <var>unit</var>. These almost always correspond with SI entities.