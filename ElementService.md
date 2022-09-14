## ElementService
class TM1py.ElementService(`rest: TM1py.Services.RestService.RestService`)

**Service to handle Object Updates for TM1 Dimension (resp. Hierarchy) Elements**
## ElementService.add_edges
add_edges(`dimension_name: str, hierarchy_name: str = None, edges: Dict[Tuple[str, str], int] = None, **kwargs`) → requests.models.Response

**Add Edges to hierarchy. Fails if one edge already exists.**
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`edges`||

Returns:  


## ElementService.add_element_attributes
add_element_attributes(`dimension_name: str, hierarchy_name: str, element_attributes: List[TM1py.Objects.ElementAttribute.ElementAttribute], **kwargs`)

**Add element attributes to hierarchy. Fails if one element attribute already exists.**
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`element_attributes`||

Returns:  


## ElementService.add_elements
add_elements(`dimension_name: str, hierarchy_name: str, elements: List[TM1py.Objects.Element.Element], **kwargs`)

**Add elements to hierarchy. Fails if one element already exists.**
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`elements`||

Returns:  


## ElementService.attribute_cube_exists
attribute_cube_exists(`dimension_name: str`, `**kwargs`) → bool

## ElementService.create
create(`dimension_name: str`, `hierarchy_name: str`, `element: TM1py.Objects.Element.Element`, `**kwargs`) → requests.models.Response

## ElementService.create_element_attribute
create_element_attribute(`dimension_name: str`, `hierarchy_name: str`, `element_attribute: TM1py.Objects.ElementAttribute.ElementAttribute`, `**kwargs`) → requests.models.Response

**like AttrInsert**
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`element_attribute`|instance of TM1py.ElementAttribute|

Returns:  


## ElementService.delete
delete(`dimension_name: str`, `hierarchy_name: str`, `element_name: str`, `**kwargs`) → requests.models.Response

## ElementService.delete_element_attribute
delete_element_attribute(`dimension_name: str`, `hierarchy_name: str`, `element_attribute: str`, `**kwargs`) → requests.models.Response

**like AttrDelete**
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`element_attribute`|instance of TM1py.ElementAttribute|

Returns:  


## ElementService.element_is_ancestor
element_is_ancestor(`dimension_name: str`, `hierarchy_name: str`, `ancestor_name: str`, `element_name: str`, `method: str = None`) → bool

**Element is Ancestor**
:Note, unlike the related function in TM1 (ELISANC or ElementIsAncestor), this function will return False
if an invalid element is passed; but will raise an exception if an invalid dimension, or hierarchy is passed  
For method you can pass 3 three values
value TI performs best, but requires admin permissions
Value ‘TM1DrillDownMember’ performs well when element is a leaf.
Value ‘Descendants’ performs well when ancestor_name and element_name are Consolidations.  
If no value is passed, function defaults to ‘TI’ for user with admin permissions
and ‘TM1DrillDownMember’ for users without admin permissions  

## ElementService.element_is_parent
element_is_parent(`dimension_name: str`, `hierarchy_name: str`, `parent_name: str`, `element_name: str`) → bool

**Element is Parent**
:Note, unlike the related function in TM1 (ELISPAR or ElementIsParent), this function will return False
:if an invalid element is passed;
:but will raise an exception if an invalid dimension, or hierarchy is passed  

## ElementService.execute_set_mdx
execute_set_mdx(`mdx: str`, `top_records: Optional[int] = None`, `member_properties: Optional[Iterable[str]] = ('Name'`, `'Weight')`, `parent_properties: Optional[Iterable[str]] = ('Name'`, `'UniqueName')`, `element_properties: Optional[Iterable[str]] = ('Type'`, `'Level')`, `**kwargs`) → List[T]

**:method to execute an MDX statement against a dimension**
|Parameter|Description|
|---|---|
|`mdx`|valid dimension mdx statement|
|`top_records: number of records to return, default`|all elements no limit|
|`member_properties`|list of member properties (e.g., Name, UniqueName, Type, Weight, Attributes/Color)|
to return, will always return the Name property
|`parent_properties`|list of parent properties (e.g., Name, UniqueName, Type, Weight, Attributes/Color)  |
to return, can be None or empty
|Parameter|Description|
|---|---|
|`element_properties`|list of element properties (e.g., Name, UniqueName, Type, Level, Index,|
Attributes/Color) to return, can be empty
Returns: dictionary of members, unique names, weights, types, and parents  

## ElementService.exists
exists(`dimension_name: str`, `hierarchy_name: str`, `element_name: str`, `**kwargs`) → bool

## ElementService.get
get(`dimension_name: str`, `hierarchy_name: str`, `element_name: str`, `**kwargs`) → TM1py.Objects.Element.Element

## ElementService.get_alias_element_attributes
get_alias_element_attributes(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → List[str]

|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||

Returns:  


## ElementService.get_all_element_identifiers
get_all_element_identifiers(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveSet

**Get all element names and alias values in a hierarchy**
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||

Returns:  


## ElementService.get_all_leaf_element_identifiers
get_all_leaf_element_identifiers(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveSet

**Get all element names and alias values for leaf elements in a hierarchy**
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||

Returns:  


## ElementService.get_attribute_of_elements
get_attribute_of_elements(`dimension_name: str`, `hierarchy_name: str`, `attribute: str`, `elements: Union[str`, `List[str]] = None`, `exclude_empty_cells: bool = True`, `element_unique_names: bool = False`) → dict

Get element name and attribute value for a set of elements in a hierarchy
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`attribute`|Name of the Attribute|
|`elements`|MDX (Set) expression or iterable of elements|
|`exclude_empty_cells`|Boolean|
|`element_unique_names`|Boolean|

Returns:  
Dict {‘01’:’Jan’, ‘02’:’Feb’}

## ElementService.get_consolidated_element_names
get_consolidated_element_names(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → List[str]

## ElementService.get_consolidated_elements
get_consolidated_elements(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → List[TM1py.Objects.Element.Element]

## ElementService.get_edges
get_edges(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → Dict[Tuple[str, str], int]

## ElementService.get_element_attribute_names
get_element_attribute_names(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → List[str]

**Get element attributes from hierarchy**
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||

Returns:  


## ElementService.get_element_attributes
get_element_attributes(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → List[TM1py.Objects.ElementAttribute.ElementAttribute]

**Get element attributes from hierarchy**
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||

Returns:  


## ElementService.get_element_identifiers
get_element_identifiers(`dimension_name: str, hierarchy_name: str, elements: Union[str, List[str]], **kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveSet

**Get all element names and alias values for a set of elements in a hierarchy**
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`elements`|MDX (Set) expression or iterable of elements|

Returns:  


## ElementService.get_element_names
get_element_names(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → List[str]

**Get all element names**
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||

Returns:  
Generator of element-names

## ElementService.get_element_principal_name
get_element_principal_name(`dimension_name: str`, `hierarchy_name: str`, `element_name: str`, `**kwargs`) → str

## ElementService.get_element_types
get_element_types(`dimension_name: str`, `hierarchy_name: str`, `skip_consolidations: bool = False`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveDict

## ElementService.get_element_types_from_all_hierarchies
get_element_types_from_all_hierarchies(`dimension_name: str`, `skip_consolidations: bool = False`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveDict

## ElementService.get_elements
get_elements(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → List[TM1py.Objects.Element.Element]

## ElementService.get_elements_by_level
get_elements_by_level(`dimension_name: str`, `hierarchy_name: str`, `level: int`, `**kwargs`) → List[str]

**Get all element names by level in a hierarchy**
|Parameter|Description|
|---|---|
|`dimension_name`|Name of the dimension|
|`hierarchy_name`|Name of the hierarchy|
|`level`|Level to filter|

Returns:  
List of element names

## ElementService.get_elements_filtered_by_attribute
get_elements_filtered_by_attribute(`dimension_name: str, hierarchy_name: str, attribute_name: str, attribute_value: Union[str, float], **kwargs`) → List[str]

**Get all elements from a hierarchy with given attribute value**
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`attribute_name`||
|`attribute_value`||

Returns:  
List of element names

## ElementService.get_elements_filtered_by_wildcard
get_elements_filtered_by_wildcard(`dimension_name: str`, `hierarchy_name: str`, `wildcard: str`, `level: int = None`, `**kwargs`) → List[str]

**Get all element names filtered by wildcard (CaseAndSpaceInsensitive) and level in a hierarchy**
|Parameter|Description|
|---|---|
|`dimension_name`|Name of the dimension|
|`hierarchy_name`|Name of the hierarchy|
|`wildcard`|wildcard to filter|
|`level`|Level to filter|

Returns:  
List of element names

## ElementService.get_leaf_element_names
get_leaf_element_names(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → List[str]

## ElementService.get_leaf_elements
get_leaf_elements(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → List[TM1py.Objects.Element.Element]

## ElementService.get_leaves_under_consolidation
get_leaves_under_consolidation(`dimension_name: str`, `hierarchy_name: str`, `consolidation: str`, `max_depth: int = None`, `**kwargs`) → List[str]

**Get all leaves under a consolidated element**
|Parameter|Description|
|---|---|
|`dimension_name`|name of dimension|
|`hierarchy_name`|name of hierarchy|
|`consolidation`|name of consolidated Element|
|`max_depth`|99 if not passed|

Returns:  


## ElementService.get_level_names
get_level_names(`dimension_name: str`, `hierarchy_name: str`, `descending: bool = True`, `**kwargs`) → List[str]

## ElementService.get_levels_count
get_levels_count(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → int

## ElementService.get_members_under_consolidation
get_members_under_consolidation(`dimension_name: str`, `hierarchy_name: str`, `consolidation: str`, `max_depth: int = None`, `leaves_only: bool = False`, `**kwargs`) → List[str]

**Get all members under a consolidated element**
|Parameter|Description|
|---|---|
|`dimension_name`|name of dimension|
|`hierarchy_name`|name of hierarchy|
|`consolidation`|name of consolidated Element|
|`max_depth`|99 if not passed|
|`leaves_only`|Only Leaf Elements or all Elements|

Returns:  


## ElementService.get_number_of_consolidated_elements
get_number_of_consolidated_elements(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → int

## ElementService.get_number_of_elements
get_number_of_elements(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → int

## ElementService.get_number_of_leaf_elements
get_number_of_leaf_elements(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → int

## ElementService.get_number_of_numeric_elements
get_number_of_numeric_elements(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → int

## ElementService.get_number_of_string_elements
get_number_of_string_elements(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → int

## ElementService.get_numeric_element_names
get_numeric_element_names(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → List[str]

## ElementService.get_numeric_elements
get_numeric_elements(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → List[TM1py.Objects.Element.Element]

## ElementService.get_parents
get_parents(`dimension_name: str`, `hierarchy_name: str`, `element_name: str`, `**kwargs`) → List[str]

## ElementService.get_parents_of_all_elements
get_parents_of_all_elements(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → Dict[str, List[str]]

## ElementService.get_process_service
get_process_service()

## ElementService.get_string_element_names
get_string_element_names(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → List[str]

## ElementService.get_string_elements
get_string_elements(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → List[TM1py.Objects.Element.Element]

## ElementService.hierarchy_exists
hierarchy_exists(`dimension_name`, `hierarchy_name`)

## ElementService.remove_edge
remove_edge(`dimension_name: str`, `hierarchy_name: str`, `parent: str`, `component: str`, `**kwargs`) → requests.models.Response

**Remove one edge from hierarchy. Fails if parent or child element doesn’t exist.**
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`parent`||
|`component`||

Returns:  


## ElementService.update
update(`dimension_name: str`, `hierarchy_name: str`, `element: TM1py.Objects.Element.Element`, `**kwargs`) → requests.models.Response
