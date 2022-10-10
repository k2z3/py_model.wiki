## DimensionService
class TM1py.DimensionService(`rest: TM1py.Services.RestService.RestService`)

**Service to handle Object Updates for TM1 Dimensions**
## DimensionService.create
create(`dimension: TM1py.Objects.Dimension.Dimension`, `**kwargs`) → requests.models.Response

**Create a dimension**
|Parameter|Description|
|---|---|
|`dimension`|instance of TM1py.Dimension|

Returns: response
## DimensionService.create_element_attributes_through_ti
create_element_attributes_through_ti(`dimension: TM1py.Objects.Dimension.Dimension`, `**kwargs`)

|`dimension. Instance of TM1py.Objects.Dimension class`||
Returns:  

## DimensionService.delete
delete(`dimension_name: str`, `**kwargs`) → requests.models.Response

**Delete a dimension**
|Parameter|Description|
|---|---|
|`dimension_name`|Name of the dimension|

Returns: 
## DimensionService.execute_mdx
execute_mdx(`dimension_name: str`, `mdx: str`, `**kwargs`) → List[T]

**Execute MDX against Dimension. **
Requires }ElementAttributes_ Cube of the dimension to exist !  
|Parameter|Description|
|---|---|
|`dimension_name`|Name of the Dimension|
|`mdx`|valid Dimension-MDX Statement|

Returns:  
List of Element names

## DimensionService.exists
exists(`dimension_name: str`, `**kwargs`) → bool

**Check if dimension exists**
Returns: 
## DimensionService.get
get(`dimension_name: str`, `**kwargs`) → TM1py.Objects.Dimension.Dimension

**Get a Dimension**
|Parameter|Description|
|---|---|
|`dimension_name`||

Returns: 
## DimensionService.get_all_names
get_all_names(`skip_control_dims: bool = False`, `**kwargs`) → List[str]

**Ask TM1 Server for list of all dimension names**
Returns: List of Strings

Example:
```
import configparser
from TM1py.Services import TM1Service
config = configparser.ConfigParser()
config.read(r"C:\Project\python\config.ini")
test = TM1Service(**config["testz"])
print(test.dimensions.get_all_names(skip_control_dims=True)[:10])

```
## DimensionService.get_number_of_dimensions
get_number_of_dimensions(`skip_control_dims: bool = False`, `**kwargs`) → int

**Ask TM1 Server for number of dimensions**
Returns: Number of dimensions
## DimensionService.update
update(`dimension: TM1py.Objects.Dimension.Dimension`, `**kwargs`)

**Update an existing dimension**
|Parameter|Description|
|---|---|
|`dimension`|instance of TM1py.Dimension|

Returns: None
## DimensionService.update_or_create
update_or_create(`dimension: TM1py.Objects.Dimension.Dimension`, `**kwargs`)

**update if exists else create**
|Parameter|Description|
|---|---|
|`dimension`||

Returns: