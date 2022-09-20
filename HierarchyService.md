## HierarchyService
class TM1py.HierarchyService(`rest: TM1py.Services.RestService.RestService`)

**Service to handle Object Updates for TM1 Hierarchies**
## HierarchyService.EDGES_WORKAROUND_VERSIONS
EDGES_WORKAROUND_VERSIONS = ('11.0.002', '11.0.003', '11.1.000')

## HierarchyService.add_edges
add_edges(`dimension_name: str, hierarchy_name: str = None, edges: Dict[Tuple[str, str], int] = None, **kwargs`) → requests.models.Response

**Add Edges to hierarchy. Fails if one edge already exists.**
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`edges`||

Returns:  


## HierarchyService.add_element_attributes
add_element_attributes(`dimension_name: str, hierarchy_name: str, element_attributes: List[TM1py.Objects.ElementAttribute.ElementAttribute], **kwargs`)

**Add element attributes to hierarchy. Fails if one element attribute already exists.**
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`element_attributes`||

Returns:  


## HierarchyService.add_elements
add_elements(`dimension_name: str, hierarchy_name: str, elements: List[TM1py.Objects.Element.Element], **kwargs`)

**Add elements to hierarchy. Fails if one element already exists.**
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`elements`||

Returns:  


## HierarchyService.create
create(`hierarchy: TM1py.Objects.Hierarchy.Hierarchy`, `**kwargs`)

**Create a hierarchy in an existing dimension**
|Parameter|Description|
|---|---|
|`hierarchy`||

Returns: 
## HierarchyService.delete
delete(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → requests.models.Response

## HierarchyService.exists
exists(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → bool

|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||

Returns:  


## HierarchyService.get
get(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → TM1py.Objects.Hierarchy.Hierarchy

**get hierarchy**
|Parameter|Description|
|---|---|
|`dimension_name`|name of the dimension|
|`hierarchy_name`|name of the hierarchy|

Returns:  


## HierarchyService.get_all_names
get_all_names(`dimension_name: str`, `**kwargs`) → List[str]

**get all names of existing Hierarchies in a dimension**
|Parameter|Description|
|---|---|
|`dimension_name`||

Returns: 
## HierarchyService.get_default_member
get_default_member(`dimension_name: str`, `hierarchy_name: str = None`, `**kwargs`) → Optional[str]

**Get the defined default_member for a Hierarchy.**
Will return the element with index 1, if default member is not specified explicitly in }HierarchyProperty Cube  
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||

Returns:  
String, name of Member

## HierarchyService.get_hierarchy_summary
get_hierarchy_summary(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → Dict[str, int]

## HierarchyService.is_balanced
is_balanced(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`)

**Check if hierarchy is balanced**
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||

Returns:  


## HierarchyService.remove_all_edges
remove_all_edges(`dimension_name: str`, `hierarchy_name: str = None`, `**kwargs`) → requests.models.Response

## HierarchyService.remove_edges_under_consolidation
remove_edges_under_consolidation(`dimension_name: str`, `hierarchy_name: str`, `consolidation_element: str`, `**kwargs`) → List[requests.models.Response]

|Parameter|Description|
|---|---|
|`dimension_name`|Name of the dimension|
|`hierarchy_name`|Name of the hierarchy|
|`consolidation_element`|Name of the Consolidated element|

Returns:  
response

## HierarchyService.update
update(`hierarchy: TM1py.Objects.Hierarchy.Hierarchy`, `**kwargs`) → List[requests.models.Response]

**update a hierarchy. It’s a two step process: **
1. Update Hierarchy
2. Update Element-Attributes  
Function caters for Bug with Edge Creation:
[https://www.ibm.com/developerworks/community/forums/html/topic?id=75f2b99e-6961-4c71-9364-1d5e1e083eff](https://www.ibm.com/developerworks/community/forums/html/topic?id=75f2b99e-6961-4c71-9364-1d5e1e083eff)  

|Parameter|Description|
|---|---|
|`hierarchy`|instance of TM1py.Hierarchy|

Returns: list of responses
## HierarchyService.update_default_member
update_default_member(`dimension_name: str`, `hierarchy_name: str = None`, `member_name: str = ''`, `**kwargs`) → requests.models.Response

**Update the default member of a hierarchy.**
Currently implemented through TI, since TM1 API does not supports default member updates yet.  
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`member_name`||

Returns:  


## HierarchyService.update_element_attributes
update_element_attributes(`hierarchy: TM1py.Objects.Hierarchy.Hierarchy`, `**kwargs`)

**Update the elementattributes of a hierarchy**
|Parameter|Description|
|---|---|
|`hierarchy`|Instance of TM1py.Hierarchy|

Returns: 
## HierarchyService.update_or_create
update_or_create(`hierarchy: TM1py.Objects.Hierarchy.Hierarchy`, `**kwargs`)

**update if exists else create**
|Parameter|Description|
|---|---|
|`Hierarchy`||

Returns: 