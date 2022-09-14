## Subset
class TM1py.Subset(`subset_name: str`, `dimension_name: str`, `hierarchy_name: str = None`, `alias: str = None`, `expression: str = None`, `elements: Iterable[str] = None`)

**Abstraction of the TM1 Subset (dynamic and static)**
## Subset.add_elements
add_elements(`elements: Iterable[str]`)

**add Elements to static subsets**
elements : list of element names

## Subset.alias
alias

## Subset.body
body

**same logic here as in TM1 : when subset has expression its dynamic, otherwise static**

## Subset.body_as_dict
body_as_dict

**same logic here as in TM1 : when subset has expression its dynamic, otherwise static**

## Subset.dimension_name
dimension_name

## Subset.elements
elements

## Subset.expression
expression

## Subset.from_dict
from_dict(`subset_as_dict: Dict[KT, VT]`) → TM1py.Objects.Subset.Subset

## Subset.from_json
from_json(`subset_as_json: str`) → TM1py.Objects.Subset.Subset

**Alternative constructor**
|Parameter|Description|
|---|---|
|subset_as_json|string, JSON|

**representation of Subset as specified in CSDL**

Returns: Subset : an instance of this class
## Subset.hierarchy_name
hierarchy_name

## Subset.is_dynamic
is_dynamic

## Subset.is_static
is_static

## Subset.name
name

## Subset.type
type
