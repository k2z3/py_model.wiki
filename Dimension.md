## Dimension
class TM1py.Dimension(`name: str`, `hierarchies: Optional[Iterable[TM1py.Objects.Hierarchy.Hierarchy]] = None`)

**Abstraction of TM1 Dimension**
A Dimension is a container for hierarchies.
## Dimension.add_hierarchy
add_hierarchy(`hierarchy: TM1py.Objects.Hierarchy.Hierarchy`)

## Dimension.body
body

## Dimension.body_as_dict
body_as_dict

## Dimension.contains_hierarchy
contains_hierarchy(`hierarchy_name: str`) → bool

## Dimension.default_hierarchy
default_hierarchy

## Dimension.from_dict
from_dict(`dimension_as_dict: Dict[KT, VT]`) → TM1py.Objects.Dimension.Dimension

## Dimension.from_json
from_json(`dimension_as_json: str`) → TM1py.Objects.Dimension.Dimension

## Dimension.get_hierarchy
get_hierarchy(`hierarchy_name: str`) → TM1py.Objects.Hierarchy.Hierarchy

## Dimension.hierarchies
hierarchies

## Dimension.hierarchy_names
hierarchy_names

## Dimension.name
name

## Dimension.remove_hierarchy
remove_hierarchy(`hierarchy_name: str`)

## Dimension.unique_name
unique_name


