## SubsetService
class TM1py.SubsetService(`rest: TM1py.Services.RestService.RestService`)

**Service to handle Object Updates for TM1 Subsets (dynamic and static)**
## SubsetService.create
create(`subset: TM1py.Objects.Subset.Subset`, `private: bool = False`, `**kwargs`) → requests.models.Response

**create subset on the TM1 Server**
|Parameter|Description|
|---|---|
|`subset`|TM1py.Subset, the subset that shall be created|
|`private`|boolean|

Returns:
string: the response

## SubsetService.delete
delete(`subset_name: str`, `dimension_name: str`, `hierarchy_name: str = None`, `private: bool = False`, `**kwargs`) → requests.models.Response

**Delete an existing subset on the TM1 Server**
|Parameter|Description|
|---|---|
|`subset_name`|String, name of the subset|
|`dimension_name`|String, name of the dimension|
|`hierarchy_name`|String, name of the hierarchy|
|`private`|Boolean|

Returns:


## SubsetService.delete_elements_from_static_subset
delete_elements_from_static_subset(`dimension_name: str`, `hierarchy_name: str`, `subset_name: str`, `private: bool`, `**kwargs`) → requests.models.Response

## SubsetService.exists
exists(`subset_name: str`, `dimension_name: str`, `hierarchy_name: str = None`, `private: bool = False`, `**kwargs`) → bool

**checks if private or public subset exists**
|Parameter|Description|
|---|---|
|`subset_name`||
|`dimension_name`||
|`hierarchy_name`||
|`private`||

Returns:
boolean

## SubsetService.get
get(`subset_name: str`, `dimension_name: str`, `hierarchy_name: str = None`, `private: bool = False`, `**kwargs`) → TM1py.Objects.Subset.Subset

**get a subset from the TM1 Server**
|Parameter|Description|
|---|---|
|`subset_name`|string, name of the subset|
|`dimension_name`|string, name of the dimension|
|`hierarchy_name`|string, name of the hierarchy|
|`private`|Boolean|

Returns:
instance of TM1py.Subset

## SubsetService.get_all_names
get_all_names(`dimension_name: str`, `hierarchy_name: str = None`, `private: bool = False`, `**kwargs`) → List[str]

**get names of all private or public subsets in a hierarchy**
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`private`|Boolean|

Returns:
List of Strings

## SubsetService.get_element_names
get_element_names(`dimension_name: str`, `hierarchy_name: str`, `subset_name: str`, `private: bool = False`, `**kwargs`)

**Get elements from existing (dynamic or static) subset**
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`subset_name`||
|`private`||
|`kwargs`||

Returns:


## SubsetService.make_static
make_static(`subset_name: str`, `dimension_name: str`, `hierarchy_name: str = None`, `private: bool = False`) → requests.models.Response

**convert a dynamic subset into static subset on the TM1 Server**
|Parameter|Description|
|---|---|
|`subset_name`|String, name of the subset|
|`dimension_name`|String, name of the dimension|
|`hierarchy_name`|String, name of the hierarchy|
|`private`|Boolean|

Returns: response

## SubsetService.update
update(`subset: TM1py.Objects.Subset.Subset`, `private: bool = False`, `**kwargs`) → requests.models.Response

**update a subset on the TM1 Server**
|Parameter|Description|
|---|---|
|`subset`|instance of TM1py.Subset.|
|`private`|Boolean|

Returns:
response

## SubsetService.update_or_create
update_or_create(`subset: TM1py.Objects.Subset.Subset`, `private: bool = False`, `**kwargs`) → requests.models.Response

**update if exists else create**
|Parameter|Description|
|---|---|
|`subset`||
|`private`||

Returns:



