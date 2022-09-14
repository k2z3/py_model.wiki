## Hierarchy
class TM1py.Hierarchy(`name: str`, `dimension_name: str`, `elements: Optional[Iterable[Element]] = None`, `element_attributes: Optional[Iterable[ElementAttribute]] = None`, `edges: Optional[Dict] = None`, `subsets: Optional[Iterable[str]] = None`, `structure: Optional[int] = None`, `default_member: Optional[str] = None`)

**Abstraction of TM1 Hierarchy**
Requires reference to a Dimension  
Elements modeled as a Dictionary where key is the element name and value an instance of TM1py.Element
```
{  

‘US’: instance of TM1py.Element,
‘CN’: instance of TM1py.Element,
‘AU’: instance of TM1py.Element
}  
```
ElementAttributes of type TM1py.Objects.ElementAttribute  
Edges are represented as a TM1py.Utils.CaseAndSpaceInsensitiveTupleDict: 
```
{  

(parent1, component1) : 10,
(parent1, component2) : 30
}  
```
Subsets is list of type TM1py.Subset  
## Hierarchy.add_component
add_component(`parent_name: str`, `component_name: str`, `weight: int`)

## Hierarchy.add_edge
add_edge(`parent: str`, `component: str`, `weight: int`)

## Hierarchy.add_element
add_element(`element_name: str, element_type: Union[str, TM1py.Objects.Element.Element.Types]`)

## Hierarchy.add_element_attribute
add_element_attribute(`name: str`, `attribute_type: str`)

## Hierarchy.balanced
balanced

## Hierarchy.body
body

## Hierarchy.body_as_dict
body_as_dict

## Hierarchy.contains_element
contains_element(`element_name: str`) → bool

## Hierarchy.default_member
default_member

## Hierarchy.dimension_name
dimension_name

## Hierarchy.edges
edges

## Hierarchy.element_attributes
element_attributes

## Hierarchy.elements
elements

## Hierarchy.from_dict
from_dict(`hierarchy_as_dict: Dict[KT, VT], dimension_name: str = None`) → TM1py.Objects.Hierarchy.Hierarchy

## Hierarchy.get_ancestors
get_ancestors(`element_name: str`, `recursive: bool = False`) → Set[TM1py.Objects.Element.Element]

## Hierarchy.get_descendant_edges
get_descendant_edges(`element_name: str`, `recursive: bool = False`) → Dict[KT, VT]

## Hierarchy.get_descendants
get_descendants(`element_name: str`, `recursive: bool = False`, `leaves_only=False`) → Set[TM1py.Objects.Element.Element]

## Hierarchy.get_element
get_element(`element_name: str`) → TM1py.Objects.Element.Element

## Hierarchy.name
name

## Hierarchy.remove_all_edges
remove_all_edges()

## Hierarchy.remove_all_elements
remove_all_elements()

## Hierarchy.remove_edge
remove_edge(`parent: str`, `component: str`)

## Hierarchy.remove_edges
remove_edges(`edges: Iterable[Tuple[str, str]]`)

## Hierarchy.remove_edges_related_to_element
remove_edges_related_to_element(`element_name: str`)

## Hierarchy.remove_element
remove_element(`element_name: str`)

## Hierarchy.remove_element_attribute
remove_element_attribute(`name: str`)

## Hierarchy.subsets
subsets

## Hierarchy.update_edge
update_edge(`parent: str`, `component: str`, `weight: int`)

## Hierarchy.update_element
update_element(`element_name: str, element_type: Union[str, TM1py.Objects.Element.Element.Types]`)
