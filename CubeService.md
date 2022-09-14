## CubeService
class TM1py.CubeService(`rest: TM1py.Services.RestService.RestService`)

**Service to handle Object Updates for TM1 Cubes**
## CubeService.check_rules
check_rules(`cube_name: str`, `**kwargs`) → requests.models.Response

**Check rules syntax for existing cube on TM1 Server**
|Parameter|Description|
|---|---|
|`cube_name`|name of a cube|

Returns: response
## CubeService.create
create(`cube: TM1py.Objects.Cube.Cube`, `**kwargs`) → requests.models.Response

**create new cube on TM1 Server**
|Parameter|Description|
|---|---|
|`cube`|instance of TM1py.Cube|

Returns: response
## CubeService.delete
delete(`cube_name: str`, `**kwargs`) → requests.models.Response

**Delete a cube in TM1**
|Parameter|Description|
|---|---|
|`cube_name`||

Returns: response
## CubeService.exists
exists(`cube_name: str`, `**kwargs`) → bool

**Check if a cube exists. Return boolean.**
|Parameter|Description|
|---|---|
|`cube_name`||

Returns: Boolean
## CubeService.get
get(`cube_name: str`, `**kwargs`) → TM1py.Objects.Cube.Cube

**get cube from TM1 Server**
|Parameter|Description|
|---|---|
|`cube_name`||

Returns: instance of TM1py.Cube
## CubeService.get_all
get_all(`**kwargs`) → List[TM1py.Objects.Cube.Cube]

**get all cubes from TM1 Server as TM1py.Cube instances**
Returns: List of TM1py.Cube instances
## CubeService.get_all_names
get_all_names(`skip_control_cubes: bool = False`, `**kwargs`) → List[str]

**Ask TM1 Server for list of all cube names**
Returns: List of Strings
## CubeService.get_all_names_with_rules
get_all_names_with_rules(`skip_control_cubes: bool = False`, `**kwargs`) → List[str]

**Ask TM1 Server for list of all cube names that have rules**
Returns: List of Strings
## CubeService.get_all_names_without_rules
get_all_names_without_rules(`skip_control_cubes: bool = False`, `**kwargs`) → List[str]

**Ask TM1 Server for list of all cube names that do not have rules**
:skip_control_cubes: bool, True will exclude control cubes from list
Returns: List of Strings  

## CubeService.get_control_cubes
get_control_cubes(`**kwargs`) → List[TM1py.Objects.Cube.Cube]

**Get all Cubes with } prefix from TM1 Server as TM1py.Cube instances**
Returns: List of TM1py.Cube instances
## CubeService.get_dimension_names
get_dimension_names(`cube_name: str`, `skip_sandbox_dimension: bool = True`, `**kwargs`) → List[str]

**get name of the dimensions of a cube in their correct order**
|Parameter|Description|
|---|---|
|`cube_name`||
|`skip_sandbox_dimension`||

Returns:  
List : [dim1, dim2, dim3, etc.]

## CubeService.get_last_data_update
get_last_data_update(`cube_name: str`, `**kwargs`) → str

## CubeService.get_measure_dimension
get_measure_dimension(`cube_name: str`, `**kwargs`) → str

## CubeService.get_model_cubes
get_model_cubes(`**kwargs`) → List[TM1py.Objects.Cube.Cube]

**Get all Cubes without } prefix from TM1 Server as TM1py.Cube instances**
Returns: List of TM1py.Cube instances
## CubeService.get_number_of_cubes
get_number_of_cubes(`skip_control_cubes: bool = False`, `**kwargs`) → int

**Ask TM1 Server for count of cubes**
Returns: int, count
## CubeService.get_random_intersection
get_random_intersection(`cube_name: str`, `unique_names: bool = False`) → List[str]

**Get a random Intersection in a cube**
used mostly for regression testing.
Not optimized, in terms of performance. Function Loads ALL elements for EACH dim…  
|Parameter|Description|
|---|---|
|`cube_name`||
|`unique_names`|unique names instead of plain element names|

Returns:  
List of elements

## CubeService.get_storage_dimension_order
get_storage_dimension_order(`cube_name: str`, `**kwargs`) → List[str]

**Get the storage dimension order of a cube**
|Parameter|Description|
|---|---|
|`cube_name`||

Returns: List of dimension names
## CubeService.load
load(`cube_name: str`, `**kwargs`) → requests.models.Response

**Load the cube into memory on the server**
|Parameter|Description|
|---|---|
|`cube_name`||

Returns: 
## CubeService.lock
lock(`cube_name: str`, `**kwargs`) → requests.models.Response

**Locks the cube to prevent any users from modifying it**
|Parameter|Description|
|---|---|
|`cube_name`||

Returns: 
## CubeService.search_for_dimension
search_for_dimension(`dimension_name: str`, `skip_control_cubes: bool = False`, `**kwargs`) → List[str]

**Ask TM1 Server for list of cube names that contain specific dimension**
|Parameter|Description|
|---|---|
|`dimension_name`|string, valid dimension name (case insensitive)|
|`skip_control_cubes`|bool, True will exclude control cubes from result|

## CubeService.search_for_dimension_substring
search_for_dimension_substring(`substring: str`, `skip_control_cubes: bool = False`, `**kwargs`) → Dict[str, List[str]]

**Ask TM1 Server for a dictinary of cube names with the dimension whose name contains the substring**
|Parameter|Description|
|---|---|
|`substring`|string to search for in dim name|
|`skip_control_cubes`|bool, True will exclude control cubes from result|

## CubeService.search_for_rule_substring
search_for_rule_substring(`substring: str`, `skip_control_cubes: bool = False`, `case_insensitive=True`, `space_insensitive=True`, `**kwargs`) → List[TM1py.Objects.Cube.Cube]

**get all cubes from TM1 Server as TM1py.Cube instances where rules for given cube contain specified substring**
|Parameter|Description|
|---|---|
|`substring`|string to search for in rules|
|`skip_control_cubes`|bool, True will exclude control cubes from result|
|`case_insensitive`|case agnostic search|
|`space_insensitive`|space agnostic search|

Returns:  
List of TM1py.Cube instances

## CubeService.unload
unload(`cube_name: str`, `**kwargs`) → requests.models.Response

**Unload the cube from memory**
|Parameter|Description|
|---|---|
|`cube_name`||

Returns: 
## CubeService.unlock
unlock(`cube_name: str`, `**kwargs`) → requests.models.Response

**Unlocks the cube to allow modifications**
|Parameter|Description|
|---|---|
|`cube_name`||

Returns: 
## CubeService.update
update(`cube: TM1py.Objects.Cube.Cube`, `**kwargs`) → requests.models.Response

**Update existing cube on TM1 Server**
|Parameter|Description|
|---|---|
|`cube`|instance of TM1py.Cube|

Returns: response
## CubeService.update_or_create
update_or_create(`cube: TM1py.Objects.Cube.Cube`, `**kwargs`) → requests.models.Response

**update if exists else create**
|Parameter|Description|
|---|---|
|`cube`||

Returns: 
## CubeService.update_storage_dimension_order
update_storage_dimension_order(`cube_name: str, dimension_names: Iterable[str]`) → float

**Update the storage dimension order of a cube**
|Parameter|Description|
|---|---|
|`cube_name`||
|`dimension_names`||

Returns:  
Float: -23.076489699337078 (percent change in memory usage)
