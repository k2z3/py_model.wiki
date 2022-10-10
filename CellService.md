## CellService
class TM1py.CellService(`tm1_rest: TM1py.Services.RestService.RestService`)

**Service to handle Read and Write operations to TM1 cubes**
## CellService.activate_transactionlog
activate_transactionlog(`*args`, `**kwargs`) → requests.models.Response

**Activate Transactionlog for one or many cubes**
|Parameter|Description|
|---|---|
|`args`|one or many cube names|

Returns: 
## CellService.begin_changeset
begin_changeset() → str

**begin a change set**

Returns: Change set ID
## CellService.check_cell_feeders
check_cell_feeders(`cube_name: str, elements: Union[Iterable[T_co], str], dimensions: Iterable[str] = None, sandbox_name: str = None, **kwargs`) → Dict[KT, VT]

**Check feeders**
|Parameter|Description|
|---|---|
|`cube_name`|name of the target cube|
|`elements`|string “Hierarchy1::Element1 &amp;&amp; Hierarchy2::Element4, Element9, Element2”|
|`dimensions`|optional. Dimension names in their natural order. Will speed up the execution! or Iterable [Element1, Element2, Element3]|
|`sandbox_name`|str|

Returns: fed cell descriptor  

## CellService.clear
clear(`cube: str`, `**kwargs`)

**Takes the cube name and keyword argument pairs of dimensions and MDX expressions:**
```
''' tm1.cells.clear(

cube=”Sales”, salesregion=”{[Sales Region].[Australia],[Sales Region].[New Zealand]}”, product=”{[Product].[ABC]}”, time=”{[Time].[2022].Children}”)
'''
```

Make sure that the keyword argument names (e.g. product) map with the dimension names (e.g. Product) in the cube.
Spaces in the dimension name (e.g., “Sales Region”) must be omitted in the keyword (e.g. “salesregion”)  
|Parameter|Description|
|---|---|
|`cube`|name of the cube|
|`kwargs`|keyword argument pairs of dimension names and mdx set expressions|

Returns:  


## CellService.clear_spread
clear_spread(`cube: str, unique_element_names: Iterable[str], sandbox_name: str = None, **kwargs`) → requests.models.Response

**Execute clear spread**
|Parameter|Description|
|---|---|
|`cube`|name of the cube|
|`unique_element_names`|target cell coordinates as unique element names (e.g. [“[d1].[c1]”,”[d2].[e3]”])|
|`sandbox_name`|str|

Returns:  

## CellService.clear_with_mdx
clear_with_mdx(`cube: str`, `mdx: str`, `sandbox_name: str = None`, `**kwargs`)

**clear a slice in a cube based on an MDX query.**
Function requires admin permissions, since TM1py uses an unbound TI with a ViewZeroOut statement.  
|Parameter|Description|
|---|---|
|`cube`|name of the cube|
|`mdx`|a valid MDX query|
|`sandbox_name`|a valid existing sandbox for the current user|
|`kwargs`||

Returns:  


## CellService.create_cellset
create_cellset(`mdx: str`, `sandbox_name: str = None`, `**kwargs`) → str

**Execute MDX in order to create cellset at server. return the cellset-id**
|Parameter|Description|
|---|---|
|`mdx`|MDX Query, as string|
|`sandbox_name`|str|

Returns:  


## CellService.create_cellset_from_view
create_cellset_from_view(`cube_name: str`, `view_name: str`, `private: bool`, `sandbox_name: str = None`, `**kwargs`) → str

**create cellset from a cube view. return the cellset-id**
|Parameter|Description|
|---|---|
|`cube_name`|String, name of the cube|
|`view_name`|String, name of the view|
|`private`|True (private) or False (public)|
|`kwargs`||
|`sandbox_name`|str|

Returns:  


## CellService.deactivate_transactionlog
deactivate_transactionlog(`*args`, `**kwargs`) → requests.models.Response

**Deactivate Transactionlog for one or many cubes**
|Parameter|Description|
|---|---|
|`args`|one or many cube names|

Returns: 
## CellService.delete_cellset
delete_cellset(`cellset_id: str`, `sandbox_name: str = None`, `**kwargs`) → requests.models.Response

**Delete a cellset**
|Parameter|Description|
|---|---|
|`cellset_id`||
|`sandbox_name`|str|

Returns:  


## CellService.drop_non_updateable_cells
drop_non_updateable_cells(`cells: Dict[KT, VT], cube_name: str, dimensions: List[str]`)

## CellService.end_changeset
end_changeset(`change_set: str`) → requests.models.Response

**end a change set**
Returns: Change set ID
## CellService.execute_mdx
execute_mdx(`mdx: str`, `cell_properties: List[str] = None`, `top: int = None`, `skip_contexts: bool = False`, `skip: int = None`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `element_unique_names: bool = True`, `skip_cell_properties: bool = False`, `use_compact_json: bool = False`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveTuplesDict

**Execute MDX and return the cells with their properties**
|Parameter|Description|
|---|---|
|`mdx`|MDX Query, as string|
|`cell_properties`|properties to be queried from the cell. E.g. Value, Ordinal, RuleDerived, …|
|`top`|Int, number of cells to return (counting from top)|
|`skip`|Int, number of cells to skip (counting from top)|
|`skip_contexts`|skip elements from titles / contexts in response|
|`skip_zeros`|skip zeros in cellset (irrespective of zero suppression in MDX / view)|
|`skip_consolidated_cells`|skip consolidated cells in cellset|
|`skip_rule_derived_cells`|skip rule derived cells in cellset|
|`sandbox_name`|str|
|`element_unique_names`|‘[d1].[h1].[e1]’ or ‘e1’|
|`skip_cell_properties`|cell values in result dictionary, instead of cell_properties dictionary|
|`use_compact_json`|bool|

Returns:  
content in sweet concise structure.

Example:
```
import configparser
from TM1py.Services import TM1Service

# Parameters for connection
config = configparser.ConfigParser()
config.read(r"C:\Project\python\config.ini")
test = TM1Service(**config["testz"])
vsMDX = 'SELECT {[RA{Rows].[RA{Rows].MEMBERS} ON 0, {[RA{Columns].[RA{Columns].MEMBERS} ON 1 FROM [RA{00.01.Test]'
print(test.cells.execute_mdx(vsMDX,top=10,element_unique_names=False, skip_cell_properties=True,use_compact_json=True))

{('1', '1'): '1', ('1', '2'): '2', ('1', '3'): '3', ('1', '4'): '4', ('1', '5'): '', ('1', '6'): '', ('1', '7'): '', ('1', '8'): '', ('1', '9'): '', ('1', '10'): ''}
```

## CellService.execute_mdx_cellcount
execute_mdx_cellcount(`mdx: str`, `sandbox_name: str = None`, `**kwargs`) → int

**Execute MDX in order to understand how many cells are in a cellset.**
Only return number of cells in the cellset. FAST!  
|Parameter|Description|
|---|---|
|`mdx`|MDX Query, as string|
|`sandbox_name`|str|

Returns:  
Number of Cells in the CellSet

## CellService.execute_mdx_csv
execute_mdx_csv(`mdx: str`, `top: int = None`, `skip: int = None`, `skip_zeros: bool = True`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `csv_dialect: Optional[csv.Dialect] = None`, `line_separator: str = '\r\n'`, `value_separator: str = '`, `'`, `sandbox_name: str = None`, `include_attributes: bool = False`, `use_iterative_json: bool = False`, `use_compact_json: bool = False`, `**kwargs`) → str

**Optimized for performance. Get csv string of coordinates and values.**
|Parameter|Description|
|---|---|
|`mdx`|Valid MDX Query|
|`top`|Int, number of cells to return (counting from top)|
|`skip`|Int, number of cells to skip (counting from top)|
|`skip_zeros`|skip zeros in cellset (irrespective of zero suppression in MDX / view)|
|`skip_consolidated_cells`|skip consolidated cells in cellset|
|`skip_rule_derived_cells`|skip rule derived cells in cellset|
|`csv_dialect`|provide all csv output settings through standard library csv.Dialect. If not provided dialect is created based on line_separator and value_separator arguments.|
|`line_separator`||
|`value_separator`||
|`sandbox_name`|str|
|`include_attributes`|include attribute columns|
|`use_iterative_json`|use iterative json parsing to reduce memory consumption significantly. Comes at a cost of 3-5% performance.|
|`use_compact_json`|bool|

Returns: String  

## CellService.execute_mdx_dataframe
execute_mdx_dataframe(`mdx: str`, `top: int = None`, `skip: int = None`, `skip_zeros: bool = True`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `include_attributes: bool = False`, `use_iterative_json: bool = False`, `use_compact_json: bool = False`, `**kwargs`) → pandas.core.frame.DataFrame

**Optimized for performance. Get Pandas DataFrame from MDX Query.**
Takes all arguments from the pandas.read_csv method:
[https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html)  
|Parameter|Description|
|---|---|
|`mdx`|Valid MDX Query|
|`top`|Int, number of cells to return (counting from top)|
|`skip`|Int, number of cells to skip (counting from top)|
|`skip_zeros`|skip zeros in cellset (irrespective of zero suppression in MDX / view)|
|`skip_consolidated_cells`|skip consolidated cells in cellset|
|`skip_rule_derived_cells`|skip rule derived cells in cellset|
|`sandbox_name`|str|
|`include_attributes`|include attribute columns|
|`use_iterative_json`|use iterative json parsing to reduce memory consumption significantly. Comes at a cost of 3-5% performance.|
|`use_compact_json`|bool|

Returns: Pandas Dataframe  

## CellService.execute_mdx_dataframe_pivot
execute_mdx_dataframe_pivot(`mdx: str`, `dropna: bool = False`, `fill_value: bool = None`, `sandbox_name: str = None`) → pandas.core.frame.DataFrame

**Execute MDX Query to get a pandas pivot data frame in the shape as specified in the Query**
|Parameter|Description|
|---|---|
|`mdx`||
|`dropna`||
|`fill_value`||
|`sandbox_name`|str|

Returns:  


## CellService.execute_mdx_dataframe_shaped
execute_mdx_dataframe_shaped(`mdx: str`, `sandbox_name: str = None`, `display_attribute: bool = False`, `**kwargs`) → pandas.core.frame.DataFrame

**Retrieves data from cube in the shape of the query.**
Dimensions on rows can be stacked. One dimension must be placed on columns. Title selections are ignored.  
|Parameter|Description|
|---|---|
|`mdx`||
|`sandbox_name`|str|
|`display_attribute`|bool, show element name or first attribute from MDX PROPERTIES clause|
|`kwargs`||

Returns:  


## CellService.execute_mdx_elements_value_dict
execute_mdx_elements_value_dict(`mdx: str`, `top: int = None`, `skip: int = None`, `skip_zeros: bool = True`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `element_separator: str = '|'`, `sandbox_name: str = None`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveDict

**Optimized for performance. Get Dict from MDX Query.**
|Parameter|Description|
|---|---|
|`mdx`|Valid MDX Query|
|`top`|Int, number of cells to return (counting from top)|
|`skip`|Int, number of cells to skip (counting from top)|
|`skip_zeros`|skip zeros in cellset (irrespective of zero suppression in MDX / view)|
|`skip_consolidated_cells`|skip consolidated cells in cellset|
|`skip_rule_derived_cells`|skip rule derived cells in cellset|
|`element_separator`|separator for the dimension element combination|
|`sandbox_name`|str|

Returns: CaseAndSpaceInsensitiveDict {‘2020|Jan|Sales’: 2000, ‘2020|Feb|Sales’: 3000}  

## CellService.execute_mdx_raw
execute_mdx_raw(`mdx: str`, `cell_properties: Iterable[str] = None`, `elem_properties: Iterable[str] = None`, `member_properties: Iterable[str] = None`, `top: int = None`, `skip_contexts: bool = False`, `skip: int = None`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `include_hierarchies: bool = False`, `use_compact_json: bool = False`, `**kwargs`) → Dict[KT, VT]

**Execute MDX and return the raw data from TM1**
|Parameter|Description|
|---|---|
|`mdx`|String, a valid MDX Query|
|`cell_properties`|List of properties to be queried from the cell. E.g. [‘Value’, ‘RuleDerived’, …]|
|`elem_properties`|List of properties to be queried from the elements. E.g. [‘Name’,’Attributes’, …]|
|`member_properties`|List of properties to be queried from the members. E.g. [‘Name’,’Attributes’, …]|
|`top`|Integer limiting the number of cells and the number or rows returned|
|`skip`|Integer limiting the number of cells and the number or rows returned|
|`skip_contexts`|skip elements from titles / contexts in response|
|`skip_zeros`|skip zeros in cellset (irrespective of zero suppression in MDX / view)|
|`skip_consolidated_cells`|skip consolidated cells in cellset|
|`skip_rule_derived_cells`|skip rule derived cells in cellset|
|`sandbox_name`|str|
|`include_hierarchies`|retrieve Hierarchies property on Axes|
|`use_compact_json`|bool|

Returns:  
Raw format from TM1.

## CellService.execute_mdx_rows_and_values
execute_mdx_rows_and_values(`mdx: str`, `element_unique_names: bool = True`, `sandbox_name: str = None`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveTuplesDict

**Execute MDX and retrieve row element names and values in a case and space insensitive dictionary**
|Parameter|Description|
|---|---|
|`mdx`||
|`element_unique_names`||
|`sandbox_name`|str|
|`kwargs`||

Returns:  


## CellService.execute_mdx_rows_and_values_string_set
execute_mdx_rows_and_values_string_set(`mdx: str`, `exclude_empty_cells: bool = True`, `sandbox_name: str = None`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveSet

**Retrieve row element names and **string** cell values in a case and space insensitive set**
|Parameter|Description|
|---|---|
|`exclude_empty_cells`||
|`mdx`||
|`sandbox_name`|str|

Returns:  


## CellService.execute_mdx_ui_array
execute_mdx_ui_array(`mdx: str`, `elem_properties: Iterable[str] = None`, `member_properties: Iterable[str] = None`, `value_precision: int = 2`, `top: int = None`, `skip: int = None`, `sandbox_name: str = None`, `use_compact_json: bool = False`, `**kwargs`)

**Useful for grids or charting libraries that want an array of cell values per row.**
Returns 3-dimensional cell structure for tabbed grids or multiple charts.
Rows and pages are dicts, addressable by their name. Proper order of rows can be obtained in headers[1]
Example ‘cells’ return format:  
```
‘cells’: {
‘10100’: {
‘Net Operating Income’: [ 19832724.72429739,
20365654.788303416,
20729201.329183243,
20480205.20121749],‘Revenue’: [ 28981046.50724231,
29512482.207418434,
29913730.038971487,
29563345.9542385]},‘10200’: {
‘Net Operating Income’: [ 9853293.623709997,
10277650.763958748,
10466934.096533755,
10333095.839474997],‘Revenue’: [ 13888143.710000003,
14300216.43,
14502421.63,
14321501.940000001]}},  
```
|Parameter|Description|
|---|---|
|`top`|Int, number of cells to return (counting from top)|
|`skip`|Int, number of cells to skip (counting from top)|
|`mdx`|a valid MDX Query|
|`elem_properties`|List of properties to be queried from the elements. E.g. [‘UniqueName’,’Attributes’]|
|`member_properties`|List of properties to be queried from the members. E.g. [‘UniqueName’,’Attributes’]|
|`value_precision`|Integer (optional) specifying number of decimal places to return|
|`sandbox_name`|str|
|`use_compact_json`|bool|

Returns:  
dict :{ titles: [], headers: [axis][], cells:{ Page0:{ Row0:{ [row values], Row1: [], …}, …}, …}}

## CellService.execute_mdx_ui_dygraph
execute_mdx_ui_dygraph(`mdx: str`, `elem_properties: Iterable[str] = None`, `member_properties: Iterable[str] = None`, `value_precision: int = 2`, `top: int = None`, `skip: int = None`, `sandbox_name: str = None`, `use_compact_json: bool = False`, `**kwargs`) → Dict[KT, VT]

**Execute MDX get dygraph dictionary**
Useful for grids or charting libraries that want an array of cell values per column
Returns 3-dimensional cell structure for tabbed grids or multiple charts
Example ‘cells’ return format:  
```
‘cells’: {
‘10100’: [
[‘Q1-2004’, 28981046.50724231, 19832724.72429739],
[‘Q2-2004’, 29512482.207418434, 20365654.788303416],
[‘Q3-2004’, 29913730.038971487, 20729201.329183243],
[‘Q4-2004’, 29563345.9542385, 20480205.20121749]],‘10200’: [
[‘Q1-2004’, 13888143.710000003, 9853293.623709997],
[‘Q2-2004’, 14300216.43, 10277650.763958748],
[‘Q3-2004’, 14502421.63, 10466934.096533755],
[‘Q4-2004’, 14321501.940000001, 10333095.839474997]]},  
```
|Parameter|Description|
|---|---|
|`top`|Int, number of cells to return (counting from top)|
|`skip`|Int, number of cells to skip (counting from top)|
|`mdx`|String, valid MDX Query|
|`elem_properties`|List of properties to be queried from the elements. E.g. [‘UniqueName’,’Attributes’]|
|`member_properties`|List of properties to be queried from the members. E.g. [‘UniqueName’,’Attributes’]|
|`value_precision`|Integer (optional) specifying number of decimal places to return|
|`sandbox_name`|str|
|`use_compact_json`|bool|

Returns:  
dict: { titles: [], headers: [axis][], cells: { Page0: [ [column name, column values], [], … ], …}}

## CellService.execute_mdx_values
execute_mdx_values(`mdx: str`, `sandbox_name: str = None`, `use_compact_json: bool = False`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `**kwargs`) → List[Union[str, float]]

**Optimized for performance. Query only raw cell values.**
Coordinates are omitted !  
|Parameter|Description|
|---|---|
|`mdx`|a valid MDX Query|
|`sandbox_name`|str|
|`use_compact_json`|bool|
|`skip_zeros`|bool|
|`skip_consolidated_cells`|bool|
|`skip_rule_derived_cells`|bool|

Returns:  
List of cell values

## CellService.execute_unbound_process
execute_unbound_process(`process: TM1py.Objects.Process.Process`, `**kwargs`) → Tuple[bool, str, str]

## CellService.execute_view
execute_view(`cube_name: str`, `view_name: str`, `private: bool = False`, `cell_properties: Iterable[str] = None`, `top: int = None`, `skip_contexts: bool = False`, `skip: int = None`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `element_unique_names: bool = True`, `skip_cell_properties: bool = False`, `use_compact_json: bool = False`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveTuplesDict


get view content as dictionary with sweet and concise structure.
Works on NativeView and MDXView !
|Parameter|Description|
|---|---|
|`cube_name`|String, name of the cube|
|`view_name`|String, name of the view|
|`private`|True (private) or False (public)|
|`cell_properties`|List, cell properties: [Values, Status, HasPicklist, etc.]|
|`private`|Boolean|
|`top`|Int, number of cells to return (counting from top)|
|`skip`|Int, number of cells to skip (counting from top)|
|`skip_contexts`|skip elements from titles / contexts in response|
|`skip_zeros`|skip zeros in cellset (irrespective of zero suppression in MDX / view)|
|`skip_consolidated_cells`|skip consolidated cells in cellset|
|`skip_rule_derived_cells`|skip rule derived cells in cellset|
|`element_unique_names`|‘[d1].[h1].[e1]’ or ‘e1’|
|`sandbox_name`|str|
|`skip_cell_properties`|cell values in result dictionary, instead of cell_properties dictionary|
|`use_compact_json`|bool|

Returns:  
Dictionary : {([dim1].[elem1], [dim2][elem6]): {‘Value’:3127.312, ‘Ordinal’:12}   ….  }

## CellService.execute_view_cellcount
execute_view_cellcount(`cube_name: str`, `view_name: str`, `private: bool = False`, `sandbox_name: str = None`, `**kwargs`) → int

**Execute cube view in order to understand how many cells are in a cellset.**
Only return number of cells in the cellset. FAST!  
|Parameter|Description|
|---|---|
|`cube_name`|String, name of the cube|
|`view_name`|String, name of the view|
|`private`|True (private) or False (public)|
|`sandbox_name`|str|

Returns:  


## CellService.execute_view_csv
execute_view_csv(`cube_name: str`, `view_name: str`, `private: bool = False`, `top: int = None`, `skip: int = None`, `skip_zeros: bool = True`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `csv_dialect: Optional[csv.Dialect] = None`, `line_separator: str = '\r\n'`, `value_separator: str = '`, `'`, `sandbox_name: str = None`, `use_iterative_json: bool = False`, `use_compact_json: bool = False`, `**kwargs`) → str

**Optimized for performance. Get csv string of coordinates and values.**
|Parameter|Description|
|---|---|
|`cube_name`|String, name of the cube|
|`view_name`|String, name of the view|
|`private`|True (private) or False (public)|
|`top`|Int, number of cells to return (counting from top)|
|`skip`|Int, number of cells to skip (counting from top)|
|`skip_zeros`|skip zeros in cellset (irrespective of zero suppression in MDX / view)|
|`skip_consolidated_cells`|skip consolidated cells in cellset|
|`skip_rule_derived_cells`|skip rule derived cells in cellset|
|`csv_dialect`|provide all csv output settings through standard library csv.Dialect If not provided dialect is created based on line_separator and value_separator arguments.|
|`line_separator`||
|`value_separator`||
|`sandbox_name`|str|
|`use_iterative_json`|use iterative json parsing to reduce memory consumption significantly. Comes at a cost of 3-5% performance.|
|`use_compact_json`|bool|

Returns: String  

## CellService.execute_view_dataframe
execute_view_dataframe(`cube_name: str`, `view_name: str`, `private: bool = False`, `top: int = None`, `skip: int = None`, `skip_zeros: bool = True`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `use_iterative_json: bool = False`, `**kwargs`) → pandas.core.frame.DataFrame

**Optimized for performance. Get Pandas DataFrame from an existing Cube View**
Context dimensions are omitted in the resulting Dataframe !
Cells with Zero/null are omitted !  
Takes all arguments from the pandas.read_csv method:
[https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html)  
|Parameter|Description|
|---|---|
|`cube_name`|String, name of the cube|
|`view_name`|String, name of the view|
|`private`|True (private) or False (public)|
|`top`|Int, number of cells to return (counting from top)|
|`skip`|Int, number of cells to skip (counting from top)|
|`skip_zeros`|skip zeros in cellset (irrespective of zero suppression in MDX / view)|
|`skip_consolidated_cells`|skip consolidated cells in cellset|
|`skip_rule_derived_cells`|skip rule derived cells in cellset|
|`sandbox_name`|str|
|`use_iterative_json`|use iterative json parsing to reduce memory consumption significantly.Comes at a cost of 3-5% performance.|

Returns: Pandas Dataframe  

## CellService.execute_view_dataframe_pivot
execute_view_dataframe_pivot(`cube_name: str`, `view_name: str`, `private: bool = False`, `dropna: bool = False`, `fill_value: bool = None`, `sandbox_name: str = None`, `**kwargs`) → pandas.core.frame.DataFrame

**Execute a cube view to get a pandas pivot dataframe, in the shape of the cube view**
|Parameter|Description|
|---|---|
|`cube_name`|String, name of the cube|
|`view_name`|String, name of the view|
|`private`|True (private) or False (public)|
|`dropna`||
|`fill_value`||
|`sandbox_name`|str|

Returns:  


## CellService.execute_view_dataframe_shaped
execute_view_dataframe_shaped(`cube_name: str`, `view_name: str`, `private: bool = False`, `sandbox_name: str = None`, `**kwargs`) → pandas.core.frame.DataFrame

**Retrieves data from cube in the shape of the query.**
Dimensions on rows can be stacked. One dimension must be placed on columns. Title selections are ignored.  
|Parameter|Description|
|---|---|
|`cube_name`||
|`view_name`||
|`private`||
|`sandbox_name`|str|
|`kwargs`||

Returns:  


## CellService.execute_view_elements_value_dict
execute_view_elements_value_dict(`cube_name: str`, `view_name: str`, `private: bool = False`, `top: int = None`, `skip: int = None`, `skip_zeros: bool = True`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `element_separator: str = '|'`, `sandbox_name: str = None`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveDict

**Optimized for performance. Get a Dict(tuple, value) from an existing Cube View**
Context dimensions are omitted in the resulting Dataframe !
Cells with Zero/null are omitted by default, but still configurable!  
|Parameter|Description|
|---|---|
|`cube_name`|String, name of the cube|
|`view_name`|String, name of the view|
|`private`|True (private) or False (public)|
|`top`|Int, number of cells to return (counting from top)|
|`skip`|Int, number of cells to skip (counting from top)|
|`skip_zeros`|skip zeros in cellset (irrespective of zero suppression in MDX / view)|
|`skip_consolidated_cells`|skip consolidated cells in cellset|
|`skip_rule_derived_cells`|skip rule derived cells in cellset|
|`element_separator`|separator for the dimension element combination|
|`sandbox_name`|str|

Returns:  
CaseAndSpaceInsensitiveDict {‘2020|Jan|Sales’: 2000, ‘2020|Feb|Sales’: 3000}

## CellService.execute_view_raw
execute_view_raw(`cube_name: str`, `view_name: str`, `private: bool = False`, `cell_properties: Iterable[str] = None`, `elem_properties: Iterable[str] = None`, `member_properties: Iterable[str] = None`, `top: int = None`, `skip_contexts: bool = False`, `skip: int = None`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `use_compact_json: bool = False`, `**kwargs`) → Dict[KT, VT]

**Execute a cube view and return the raw data from TM1**
|Parameter|Description|
|---|---|
|`cube_name`|String, name of the cube|
|`view_name`|String, name of the view|
|`private`|True (private) or False (public)|
|`cell_properties`|List of properties to be queried from the cell. E.g. [‘Value’, ‘RuleDerived’, …]|
|`elem_properties`|List of properties to be queried from the elements. E.g. [‘Name’,’Attributes’, …]|
|`member_properties`|List of properties to be queried from the members. E.g. [‘Name’,’Attributes’, …]|
|`top`|Integer limiting the number of cells and the number or rows returned|
|`skip_contexts`|skip elements from titles / contexts in response|
|`skip`|Integer limiting the number of cells and the number or rows returned|
|`skip_zeros`|skip zeros in cellset (irrespective of zero suppression in MDX / view)|
|`skip_consolidated_cells`|skip consolidated cells in cellset|
|`skip_rule_derived_cells`|skip rule derived cells in cellset|
|`sandbox_name`|str|
|`use_compact_json`|bool|

Returns:  
Raw format from TM1.

## CellService.execute_view_rows_and_values
execute_view_rows_and_values(`cube_name: str`, `view_name: str`, `private: bool = False`, `element_unique_names: bool = True`, `sandbox_name: str = None`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveTuplesDict

**Execute cube view and retrieve row element names and values in a case and space insensitive dictionary**
|Parameter|Description|
|---|---|
|`cube_name`|String, name of the cube|
|`view_name`|String, name of the view|
|`private`|True (private) or False (public)|
|`element_unique_names`||
|`sandbox_name`|str|
|`kwargs`||

Returns:  


## CellService.execute_view_rows_and_values_string_set
execute_view_rows_and_values_string_set(`cube_name: str`, `view_name: str`, `private: bool = False`, `exclude_empty_cells: bool = True`, `sandbox_name: str = None`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveSet

**Retrieve row element names and **string** cell values in a case and space insensitive set**
|Parameter|Description|
|---|---|
|`cube_name`|String, name of the cube|
|`view_name`|String, name of the view|
|`private`|True (private) or False (public)|
|`exclude_empty_cells`||
|`sandbox_name`|str|

Returns:  


## CellService.execute_view_ui_array
execute_view_ui_array(`cube_name: str`, `view_name: str`, `private: bool = False`, `elem_properties: Iterable[str] = None`, `member_properties: Iterable[str] = None`, `value_precision: int = 2`, `top: int = None`, `skip: int = None`, `sandbox_name: str = None`, `use_compact_json: bool = False`, `**kwargs`)

**Useful for grids or charting libraries that want an array of cell values per row.**
Returns 3-dimensional cell structure for tabbed grids or multiple charts.
Rows and pages are dicts, addressable by their name. Proper order of rows can be obtained in headers[1]
Example ‘cells’ return format:  
```
‘cells’: {
‘10100’: {
‘Net Operating Income’: [ 19832724.72429739,
20365654.788303416,
20729201.329183243,
20480205.20121749],‘Revenue’: [ 28981046.50724231,
29512482.207418434,
29913730.038971487,
29563345.9542385]},‘10200’: {
‘Net Operating Income’: [ 9853293.623709997,
10277650.763958748,
10466934.096533755,
10333095.839474997],‘Revenue’: [ 13888143.710000003,
14300216.43,
14502421.63,
14321501.940000001]}},  
```
|Parameter|Description|
|---|---|
|`top`|Int, number of cells to return (counting from top)|
|`skip`|Int, number of cells to skip (counting from top)|
|`cube_name`|String, name of the cube|
|`view_name`|String, name of the view|
|`private`|True (private) or False (public)|
|`elem_properties`|List of properties to be queried from the elements. E.g. [‘UniqueName’,’Attributes’]|
|`member_properties`|List properties to be queried from the member. E.g. [‘Name’, ‘UniqueName’]|
|`value_precision`|Integer (optional) specifying number of decimal places to return|
|`sandbox_name`|str|
|`use_compact_json`|bool|

Returns:  
dict :{ titles: [], headers: [axis][], cells:{ Page0:{ Row0: {[row values], Row1: [], …}, …}, …}}

## CellService.execute_view_ui_dygraph
execute_view_ui_dygraph(`cube_name: str`, `view_name: str`, `private: bool = False`, `elem_properties: Iterable[str] = None`, `member_properties: Iterable[str] = None`, `value_precision: int = 2`, `top: int = None`, `skip: int = None`, `sandbox_name: str = None`, `use_compact_json: bool = False`, `**kwargs`)

**Useful for grids or charting libraries that want an array of cell values per row.**
Returns 3-dimensional cell structure for tabbed grids or multiple charts.
Rows and pages are dicts, addressable by their name. Proper order of rows can be obtained in headers[1]
Example ‘cells’ return format:  
```
‘cells’: {
‘10100’: {
‘Net Operating Income’: [ 19832724.72429739,
20365654.788303416,
20729201.329183243,
20480205.20121749],‘Revenue’: [ 28981046.50724231,
29512482.207418434,
29913730.038971487,
29563345.9542385]},‘10200’: {
‘Net Operating Income’: [ 9853293.623709997,
10277650.763958748,
10466934.096533755,
10333095.839474997],‘Revenue’: [ 13888143.710000003,
14300216.43,
14502421.63,
14321501.940000001]}},  
```
|Parameter|Description|
|---|---|
|`top`|Int, number of cells to return (counting from top)|
|`skip`|Int, number of cells to skip (counting from top)|
|`cube_name`|cube name|
|`view_name`|view name|
|`private`|True (private) or False (public)|
|`elem_properties`|List of properties to be queried from the elements. E.g. [‘UniqueName’,’Attributes’]|
|`member_properties`|List of properties to be queried from the members. E.g. [‘UniqueName’,’Attributes’]|
|`value_precision`|Integer (optional) specifying number of decimal places to return|
|`sandbox_name`|str|
|`use_compact_json`|bool|

Returns:  


## CellService.execute_view_values
execute_view_values(`cube_name: str`, `view_name: str`, `private: bool = False`, `sandbox_name: str = None`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `use_compact_json: bool = False`, `**kwargs`) → List[Union[str, float]]

**Execute view and retrieve only the cell values**
|Parameter|Description|
|---|---|
|`cube_name`|String, name of the cube|
|`view_name`|String, name of the view|
|`private`|True (private) or False (public)|
|`sandbox_name`|str|
|`use_compact_json`|bool|
|`skip_zeros`|bool|
|`skip_consolidated_cells`|bool|
|`skip_rule_derived_cells`|bool|
|`kwargs`||

Returns:  


## CellService.extract_cellset
extract_cellset(`cellset_id: str`, `cell_properties: Iterable[str] = None`, `top: int = None`, `skip: int = None`, `delete_cellset: bool = True`, `skip_contexts: bool = False`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `element_unique_names: bool = True`, `skip_cell_properties: bool = False`, `use_compact_json: bool = False`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveTuplesDict

**Execute cellset and return the cells with their properties**
|Parameter|Description|
|---|---|
|`skip_contexts`||
|`delete_cellset`||
|`cellset_id`||
|`cell_properties`|properties to be queried from the cell. E.g. Value, Ordinal, RuleDerived, …|
|`top`|Int, number of cells to return (counting from top)|
|`skip`|Int, number of cells to skip (counting from top)|
|`skip_zeros`|skip zeros in cellset (irrespective of zero suppression in MDX / view)|
|`skip_consolidated_cells`|skip consolidated cells in cellset|
|`skip_rule_derived_cells`|skip rule derived cells in cellset|
|`sandbox_name`|str|
|`element_unique_names`|‘[d1].[h1].[e1]’ or ‘e1’|
|`skip_cell_properties`|cell values in result dictionary, instead of cell_properties dictionary|
|`use_compact_json`|bool|

Returns:  
Content in sweet concise strcuture.

## CellService.extract_cellset_cellcount
extract_cellset_cellcount(`cellset_id: str`, `sandbox_name: str = None`, `**kwargs`) → int

**Retrieve number of cells in the cellset**
|Parameter|Description|
|---|---|
|`cellset_id`||
|`sandbox_name`|str|
|`kwargs`||

Returns:  


## CellService.extract_cellset_cells_raw
extract_cellset_cells_raw(`cellset_id: str`, `cell_properties: Iterable[str] = None`, `top: int = None`, `skip: int = None`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `**kwargs`)

## CellService.extract_cellset_composition
extract_cellset_composition(`cellset_id: str`, `sandbox_name: str = None`, `**kwargs`)

**Retrieve composition of dimensions on the axes in the cellset**
|Parameter|Description|
|---|---|
|`cellset_id`||
|`kwargs`||
|`sandbox_name`|str|

Returns:  


## CellService.extract_cellset_csv
extract_cellset_csv(`cellset_id: str`, `top: int = None`, `skip: int = None`, `skip_zeros: bool = True`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `csv_dialect: Optional[csv.Dialect] = None`, `line_separator: str = '\r\n'`, `value_separator: str = '`, `'`, `sandbox_name: str = None`, `include_attributes: bool = False`, `use_compact_json: bool = False`, `include_headers: bool = True`, `**kwargs`) → str

**Execute cellset and return only the ‘Content’, in csv format**
|Parameter|Description|
|---|---|
|`cellset_id`|String; ID of existing cellset|
|`top`|Int, number of cells to return (counting from top)|
|`skip`|Int, number of cells to skip (counting from top)|
|`skip_zeros`|skip zeros in cellset (irrespective of zero suppression in MDX / view)|
|`skip_consolidated_cells`|skip consolidated cells in cellset|
|`skip_rule_derived_cells`|skip rule derived cells in cellset|
|`csv_dialect`|provide all csv output settings through standard library csv.Dialect If not provided dialect is created based on line_separator and value_separator arguments.|
|`line_separator`||
|`value_separator`||
|`sandbox_name`|str|
|`include_attributes`|include attribute columns|
|`use_compact_json`|bool|
|`include_headers`|bool|

Returns: Raw format from TM1.  

## CellService.extract_cellset_csv_iter_json
extract_cellset_csv_iter_json(`cellset_id: str`, `top: int = None`, `skip: int = None`, `skip_zeros: bool = True`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `csv_dialect: Optional[csv.Dialect] = None`, `line_separator: str = '\r\n'`, `value_separator: str = '`, `'`, `sandbox_name: str = None`, `include_attributes: bool = False`, `**kwargs`) → str

**Execute cellset and return only the ‘Content’, in csv format**
|Parameter|Description|
|---|---|
|`cellset_id`|String; ID of existing cellset|
|`top`|Int, number of cells to return (counting from top)|
|`skip`|Int, number of cells to skip (counting from top)|
|`skip_zeros`|skip zeros in cellset (irrespective of zero suppression in MDX / view)|
|`skip_consolidated_cells`|skip consolidated cells in cellset|
|`skip_rule_derived_cells`|skip rule derived cells in cellset|
|`csv_dialect`|provide all csv output settings through standard library csv.Dialect If not provided dialect is created based on line_separator and value_separator arguments.|
|`line_separator`||
|`value_separator`||
|`sandbox_name`|str|
|`include_attributes`|boolean|

Returns: Raw format from TM1.  

## CellService.extract_cellset_dataframe
extract_cellset_dataframe(`cellset_id: str`, `top: int = None`, `skip: int = None`, `skip_zeros: bool = True`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `include_attributes: bool = False`, `use_iterative_json: bool = False`, `use_compact_json: bool = False`, `**kwargs`) → pandas.core.frame.DataFrame

**Build pandas data frame from cellset_id**
|Parameter|Description|
|---|---|
|`cellset_id`||
|`top`|Int, number of cells to return (counting from top)|
|`skip`|Int, number of cells to skip (counting from top)|
|`skip_zeros`|skip zeros in cellset (irrespective of zero suppression in MDX / view)|
|`skip_consolidated_cells`|skip consolidated cells in cellset|
|`skip_rule_derived_cells`|skip rule derived cells in cellset|
|`sandbox_name`|str|
|`include_attributes`|include attribute columns|
|`use_iterative_json`|use iterative json parsing to reduce memory consumption significantly. Comes at a cost of 3-5% performance.|
|`use_compact_json`|bool|
|`kwargs`||

Returns:  

## CellService.extract_cellset_dataframe_pivot
extract_cellset_dataframe_pivot(`cellset_id: str`, `dropna: bool = False`, `fill_value: bool = False`, `sandbox_name: str = None`, `use_compact_json: bool = False`, `**kwargs`) → pandas.core.frame.DataFrame

**Extract a pivot table (pandas dataframe) from a cellset in TM1**
|Parameter|Description|
|---|---|
|`cellset_id`||
|`dropna`||
|`fill_value`||
|`kwargs`||
|`sandbox_name`|str|
|`use_compact_json`|bool|

Returns:  


## CellService.extract_cellset_dataframe_shaped
extract_cellset_dataframe_shaped(`cellset_id: str`, `sandbox_name: str = None`, `display_attribute: bool = False`, `**kwargs`) → pandas.core.frame.DataFrame

**Retrieves data from cellset in the shape of the query.**
Dimensions on rows can be stacked. One dimension must be placed on columns. Title selections are ignored.  
|Parameter|Description|
|---|---|
|`cellset_id`||
|`sandbox_name`|str|
|`display_attribute`|bool, show element name or first attribute from MDX PROPERTIES clause  |

## CellService.extract_cellset_metadata_raw
extract_cellset_metadata_raw(`cellset_id: str`, `elem_properties: Iterable[str] = None`, `member_properties: Iterable[str] = None`, `top: int = None`, `skip: int = None`, `skip_contexts: bool = False`, `include_hierarchies: bool = False`, `sandbox_name: str = None`, `**kwargs`)

## CellService.extract_cellset_raw
extract_cellset_raw(`cellset_id: str`, `cell_properties: Iterable[str] = None`, `elem_properties: Iterable[str] = None`, `member_properties: Iterable[str] = None`, `top: int = None`, `skip: int = None`, `skip_contexts: bool = False`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `include_hierarchies: bool = False`, `use_compact_json: bool = False`, `**kwargs`) → Dict[KT, VT]

**Extract full cellset data and return the raw data from TM1**
|Parameter|Description|
|---|---|
|`cellset_id`|String; ID of existing cellset|
|`cell_properties`|List of properties to be queried from cells. E.g. [‘Value’, ‘RuleDerived’, …]|
|`elem_properties`|List of properties to be queried from elements. E.g. [‘UniqueName’,’Attributes’, …]|
|`member_properties`|List properties to be queried from the member. E.g. [‘Name’, ‘UniqueName’]|
|`top`|Integer limiting the number of cells and the number or rows returned|
|`skip`|Integer limiting the number of cells and the number or rows returned|
|`skip_contexts`||
|`skip_zeros`|skip zeros in cellset (irrespective of zero suppression in MDX / view)|
|`skip_consolidated_cells`|skip consolidated cells in cellset|
|`skip_rule_derived_cells`|skip rule derived cells in cellset|
|`sandbox_name`|str|
|`include_hierarchies`|retrieve Hierarchies property on Axes|
|`use_compact_json`|bool|

Returns:  
Raw format from TM1.

## CellService.extract_cellset_raw_response
extract_cellset_raw_response(`cellset_id: str`, `cell_properties: Iterable[str] = None`, `elem_properties: Iterable[str] = None`, `member_properties: Iterable[str] = None`, `top: int = None`, `skip: int = None`, `skip_contexts: bool = False`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `include_hierarchies: bool = False`, `**kwargs`) → requests.models.Response

**Extract full cellset data and return the raw data from TM1**
|Parameter|Description|
|---|---|
|`cellset_id`|String; ID of existing cellset|
|`cell_properties`|List of properties to be queried from cells. E.g. [‘Value’, ‘RuleDerived’, …]|
|`elem_properties`|List of properties to be queried from elements. E.g. [‘UniqueName’,’Attributes’, …]|
|`member_properties`|List properties to be queried from the member. E.g. [‘Name’, ‘UniqueName’]|
|`top`|Integer limiting the number of cells and the number or rows returned|
|`skip`|Integer limiting the number of cells and the number or rows returned|
|`skip_contexts`||
|`skip_zeros`|skip zeros in cellset (irrespective of zero suppression in MDX / view)|
|`skip_consolidated_cells`|skip consolidated cells in cellset|
|`skip_rule_derived_cells`|skip rule derived cells in cellset|
|`sandbox_name`|str|
|`include_hierarchies`|retrieve Hierarchies property on Axes|

Returns:  
Raw format from TM1.

## CellService.extract_cellset_rows_and_values
extract_cellset_rows_and_values(`cellset_id: str`, `element_unique_names: bool = True`, `sandbox_name: str = None`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveTuplesDict

**Retrieve row element names and values in a case and space insensitive dictionary**
|Parameter|Description|
|---|---|
|`cellset_id`||
|`element_unique_names`||
|`kwargs`||
|`sandbox_name`|str|

Returns:  


## CellService.extract_cellset_values
extract_cellset_values(`cellset_id: str`, `sandbox_name: str = None`, `use_compact_json: bool = False`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `**kwargs`) → List[Union[str, float]]

**Extract cellset data and return only the cells and values**
|Parameter|Description|
|---|---|
|`cellset_id`|String; ID of existing cellset|
|`sandbox_name`|str|
|`use_compact_json`|bool|
|`skip_zeros`|bool|
|`skip_consolidated_cells`|bool|
|`skip_rule_derived_cells`|bool|

Returns:  
Raw format from TM1.

## CellService.generate_enable_sandbox_ti
generate_enable_sandbox_ti(`sandbox_name`)

## CellService.get_cellset_cells_count
get_cellset_cells_count(`mdx: str`) → int

**Execute MDX in order to understand how many cells are in a cellset**
|Parameter|Description|
|---|---|
|`mdx`|MDX Query, as string|

Returns: Number of Cells in the CellSet
## CellService.get_cube_service
get_cube_service()

## CellService.get_dimension_names_for_writing
get_dimension_names_for_writing(`cube_name: str`, `**kwargs`) → List[str]

**Get dimensions of a cube. Skip sandbox dimension**
|Parameter|Description|
|---|---|
|`cube_name`||
|`kwargs`||

Returns:  


## CellService.get_element_service
get_element_service()

## CellService.get_elements_from_all_measure_hierarchies
get_elements_from_all_measure_hierarchies(`cube_name: str`) → Dict[str, str]

## CellService.get_error_log_file_content
get_error_log_file_content(`file_name: str`, `**kwargs`) → str

## CellService.get_value
get_value(`cube_name: str`, `element_string: str`, `dimensions: List[str] = None`, `sandbox_name: str = None`, `**kwargs`) → Union[str, float]

**Element_String describes the Dimension-Hierarchy-Element arrangement**
|Parameter|Description|
|---|---|
|`cube_name`|Name of the cube|
|`element_string`|“Hierarchy1::Element1 &amp;&amp; Hierarchy2::Element4, Element9, Element2”|
|`dimensions`|List of dimension names in correct order|
|`sandbox_name`|str|

- Dimensions are not specified! They are derived from the position.
- The , separates the element-selections
- If more than one hierarchy is selected per dimension &amp;&amp; splits the elementselections
- If no Hierarchy is specified. Default Hierarchy will be addressed|

Returns:  


## CellService.get_view_content
get_view_content(`cube_name: str`, `view_name: str`, `cell_properties: Iterable[str] = None`, `private: bool = False`, `top: int = None`)

## CellService.relative_proportional_spread
relative_proportional_spread(`value: float, cube: str, unique_element_names: Iterable[str], reference_unique_element_names: Iterable[str], reference_cube: str = None, sandbox_name: str = None, **kwargs`) → requests.models.Response

**Execute relative proportional spread**
|Parameter|Description|
|---|---|
|`value`|value to be spread|
|`cube`|name of the cube|
|`unique_element_names`|target cell coordinates as unique element names (e.g. [“[d1].[c1]”,”[d2].[e3]”])|
|`reference_cube`|name of the reference cube. Can be None|
|`reference_unique_element_names`|reference cell coordinates as unique element names|
|`sandbox_name`|str|

Returns:  


## CellService.sandbox_exists
sandbox_exists(`sandbox_name`) → bool

## CellService.trace_cell_calculation
trace_cell_calculation(`cube_name: str, elements: Union[Iterable[T_co], str], dimensions: Iterable[str] = None, sandbox_name: str = None, depth: int = 1, **kwargs`) → Dict[KT, VT]

**Trace cell calculation at specified coordinates**
|Parameter|Description|
|---|---|
|`cube_name`|name of the target cube|
|`elements`|string “Hierarchy1::Element1 &amp;&amp; Hierarchy2::Element4, Element9, Element2”|
|`dimensions`|optional. Dimension names in their natural order. Will speed up the execution!|
|`sandbox_name`|str|
|`depth`|optional. Depth of the component trace that will be returned. Deeper traces take longer. Dimensions are not specified! They are derived from the position. The , separates the element-selections. If more than one hierarchy is selected per dimension &amp;&amp; splits the elementselections. If no Hierarchy is specified, default Hierarchy will be addressed or Iterable [Element1, Element2, Element3]|

Returns: trace json string  

## CellService.trace_cell_feeders
trace_cell_feeders(`cube_name: str, elements: Union[Iterable[T_co], str], dimensions: Iterable[str] = None, sandbox_name: str = None, **kwargs`) → Dict[KT, VT]

**Trace feeders from a cell**
|Parameter|Description|
|---|---|
|`cube_name`|name of the target cube|
|`elements`|string “Hierarchy1::Element1 &amp;&amp; Hierarchy2::Element4, Element9, Element2”. Dimensions are not specified! They are derived from the position.  The , separates the element-selections. If more than one hierarchy is selected per dimension &amp;&amp; splits the elementselections. If no Hierarchy is specified, default Hierarchy will be addressed or Iterable [Element1, Element2, Element3]|
|`dimensions`|optional. Dimension names in their natural order. Will speed up the execution!|
|`sandbox_name`|str|

Returns: feeder trace  

## CellService.transaction_log_is_active
transaction_log_is_active(`cube_name: str`) → bool

## CellService.undo_changeset
undo_changeset(`changeset: str`) → requests.models.Response

**undo a changeset. Similar to rolling back transactions.**
Returns: Change set ID
## CellService.update_cellset
update_cellset(`cellset_id: str, values: Iterable[T_co], sandbox_name: str = None, changeset: str = None, **kwargs`) → requests.models.Response

**Write values into cellset**
Number of values must match the number of cells in the cellset  
|Parameter|Description|
|---|---|
|`cellset_id`||
|`values`|iterable with Numeric and String values|
|`sandbox_name`|str|
|`changeset`||

Returns:  


## CellService.write
write(`cube_name: str, cellset_as_dict: Dict[KT, VT], dimensions: Iterable[str] = None, increment: bool = False, deactivate_transaction_log: bool = False, reactivate_transaction_log: bool = False, sandbox_name: str = None, use_ti=False, use_changeset: bool = False, precision: int = None, skip_non_updateable: bool = False, measure_dimension_elements: Dict[KT, VT] = None, **kwargs`) → Optional[str]

**Write values to a cube**
Same signature as write_values method, but faster since it uses write_values_through_cellset
behind the scenes.  
Supports incrementing cell values through optional increment argument
Spreading through spreading shortcuts is not supported!  
|Parameter|Description|
|---|---|
|`cube_name`|name of the cube|
|`cellset_as_dict`|{(elem_a, elem_b, elem_c): 243, (elem_d, elem_e, elem_f) : 109}|
|`dimensions`|optional. Dimension names in their natural order. Will speed up the execution!|
|`increment`|increment or update cell values|
|`deactivate_transaction_log`|deactivate before writing|
|`reactivate_transaction_log`|reactivate after writing|
|`sandbox_name`|str|
|`use_ti`|Use unbound process to write. Requires admin permissions. causes massive performance improvement.|
|`use_changeset`|Enable ChangesetID: True or False|
|`precision`|max precision when writhing through unbound process. Necessary when dealing with large numbers to avoid “number too long” TI syntax error.|
|`skip_non_updateable`|skip cells that are not updateable (e.g. rule derived or consolidated)|
|`measure_dimension_elements`|dictionary of measure elements and their types to improve performance when use_ti is True. When all written values are numeric you can pass a default dict with default key ‘Numeric’|

Returns: changeset or None  

## CellService.write_async
write_async(`cube_name: str, cells: Dict[KT, VT], slice_size: int, max_workers: int, dimensions: Iterable[str] = None, increment: bool = False, deactivate_transaction_log: bool = False, reactivate_transaction_log: bool = False, sandbox_name: str = None, precision: int = None, measure_dimension_elements: Dict[KT, VT] = None, **kwargs`) → Optional[str]

**Write asynchronously**
|Parameter|Description|
|---|---|
|`cube_name`||
|`cells`||
|`slice_size`||
|`max_workers`||
|`dimensions`||
|`increment`||
|`deactivate_transaction_log`||
|`reactivate_transaction_log`||
|`sandbox_name`||
|`precision`|max precision when writhing through unbound process. Necessary to decrease when dealing with large numbers to avoid “number too long” TI syntax error.|
|`measure_dimension_elements`|dictionary of measure elements and their types to improve performance when use_ti is True.|
|`kwargs`||
Returns:  

## CellService.write_dataframe
write_dataframe(`cube_name: str`, `data: pandas.core.frame.DataFrame`, `dimensions: Iterable[str] = None`, `increment: bool = False`, `deactivate_transaction_log: bool = False`, `reactivate_transaction_log: bool = False`, `sandbox_name: str = None`, `use_ti: bool = False`, `use_changeset: bool = False`, `precision: int = None`, `skip_non_updateable: bool = False`, `measure_dimension_elements: Dict[KT`, `VT] = None`, `sum_numeric_duplicates: bool = True`, `**kwargs`) → str

**Function expects same shape as execute_mdx_dataframe returns.**
Column order must match dimensions in the target cube with an additional column for the values.
Column names are not relevant.
|Parameter|Description|
|---|---|
|`cube_name`||
|`data`|Pandas Data Frame|
|`dimensions`||
|`increment`||
|`deactivate_transaction_log`||
|`reactivate_transaction_log`||
|`sandbox_name`||
|`use_ti`||
|`use_changeset: Enable ChangesetID`|True or False|
|`precision`|max precision when writhing through unbound process.Necessary when dealing with large numbers to avoid “number too long” TI syntax error.|
|`skip_non_updateable`|skip cells that are not updateable (e.g. rule derived or consolidated)|
|`measure_dimension_elements`|dictionary of measure elements and their types to improve performance when use_ti is True. When all written values are numeric you can pass a default dict with default key ‘Numeric’|
|sum_numeric_duplicates|Aggregate numerical values for duplicated intersections|

Returns: changeset or None  

## CellService.write_dataframe_async
write_dataframe_async(`cube_name: str`, `data: pandas.core.frame.DataFrame`, `slice_size_of_dataframe: int`, `max_workers: int`, `dimensions: Iterable[str] = None`, `increment: bool = False`, `sandbox_name: str = None`, `deactivate_transaction_log: bool = False`, `reactivate_transaction_log: bool = False`, `**kwargs`)

**Write DataFrame into a cube using unbound TI processes in a multi-threading way. Requires admin permissions.**
For a DataFrame with  1,000,000 rows, this function will at least save half of runtime compared with write_dataframe function.
Column order must match dimensions in the target cube with an additional column for the values.
Column names are not relevant.

|Parameter|Description|
|---|---|
|`cube_name`||
|`data`|Pandas Data Frame|
|`slice_size_of_dataframe`|Number of rows for each DataFrame slice, e.g. 10000|
|`max_workers`|Max number of threads, e.g. 14|
|`dimensions`||
|`increment`|increment or update cell values. Defaults to False.|
|`sandbox_name`|name of the sandbox or None|
|`deactivate_transaction_log`||
|`reactivate_transaction_log`||

Returns: the Future’s result or raise exception.  

## CellService.write_through_cellset
write_through_cellset(`cube_name: str, cellset_as_dict: Dict[KT, VT], dimensions: Iterable[str] = None, increment: bool = False, deactivate_transaction_log: bool = False, reactivate_transaction_log: bool = False, sandbox_name: str = None, use_changeset: bool = False, skip_non_updateable: bool = False, **kwargs`) → str

## CellService.write_through_unbound_process
write_through_unbound_process(`cube_name: str, cellset_as_dict: Dict[KT, VT], increment: bool = False, sandbox_name: str = None, precision: int = None, skip_non_updateable: bool = False, measure_dimension_elements: Dict[KT, VT] = None, is_attribute_cube: bool = None, **kwargs`)

**Writes data back to TM1 via an unbound TI process**
|Parameter|Description|
|---|---|
|`cube_name`|str|
|`cellset_as_dict`||
|`increment`|increment or update cell values|
|`sandbox_name`|str|
|`precision`|max precision when writhing through unbound process.|
|`skip_non_updateable`|skip cells that are not updateable (e.g. rule derived or consolidated)|
|`measure_dimension_elements`|pass dictionary of measure elements and their types to improve performance. When all written values are numeric you can pass a defaultdict with default key: ‘Numeric’|
|`is_attribute_cube bool or None`||
|`kwargs`||

Returns: Success: bool, Messages: list, ChangeSet: None  

## CellService.write_value
write_value(`value: Union[str, float], cube_name: str, element_tuple: Iterable[T_co], dimensions: Iterable[str] = None, sandbox_name: str = None, **kwargs`) → requests.models.Response

**Write value into cube at specified coordinates**
|Parameter|Description|
|---|---|
|`value`|the actual value|
|`cube_name`|name of the target cube|
|`element_tuple`|target coordinates|
|`dimensions`|optional. Dimension names in their natural order. Will speed up the execution!|
|`sandbox_name`|str|

Returns:  
response

## CellService.write_values
write_values(`cube_name: str, cellset_as_dict: Dict[KT, VT], dimensions: Iterable[str] = None, sandbox_name: str = None, changeset: str = None, **kwargs`) → str

**Write values to a cube**
For cellsets with  1000 cells look into write or write_values_through_cellset
Supports spreading shortcuts  
|Parameter|Description|
|---|---|
|`cube_name`|name of the cube|
|`cellset_as_dict`|{(elem_a, elem_b, elem_c): 243, (elem_d, elem_e, elem_f) : 109}|
|`dimensions`|optional. Dimension names in their natural order. Will speed up the execution!|
|`sandbox_name`|str|
|`changeset`|str|

Returns:  
Response

## CellService.write_values_through_cellset
write_values_through_cellset(`mdx: str, values: Iterable[T_co], increment: bool = False, sandbox_name: str = None, **kwargs`) → str

**Significantly faster than write_values function**
Cellset gets created according to MDX Expression. For instance:
```
[[61, 29 ,13],
[42, 54, 15],
[17, 28, 81]]  
Each value in the cellset can be addressed through its position: The ordinal integer value.
Ordinal-enumeration goes from top to bottom from left to right
Number 61 has Ordinal 0, 29 has Ordinal 1, etc.  
The order of the iterable determines the insertion point in the cellset.
For instance:
[91, 85, 72, 68, 51, 42, 35, 28, 11]  
would lead to:
[[91, 85 ,72],
[68, 51, 42],
[35, 28, 11]]  
```
When writing large datasets into TM1 Cubes it can be convenient to call this function asynchronously.  
|Parameter|Description|
|---|---|
|`mdx`|Valid MDX Expression.|
|`values`|List of values. The Order of the List/ Iterable determines the insertion point in the cellset.|
|`increment`|increment or update cells|
|`sandbox_name`|str|

Returns:  
changeset: str
