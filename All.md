## Parameters:
|Parameter|Description|
|---|---|
|`annotation`|instance of TM1py.Annotation|

# Developer Interface

This part of the documentation covers all the classes of TM1py.

## TM1 Services
## AnnotationService
class TM1py.AnnotationService(`rest: TM1py.Services.RestService.RestService`)

**Service to handle Object Updates for TM1 CellAnnotations**
## AnnotationService.create
create(`annotation: TM1py.Objects.Annotation.Annotation`, `**kwargs`) → requests.models.Response

**create an Annotation**
## Parameters:
|Parameter|Description|
|---|---|
|`annotation`|instance of TM1py.Annotation|

## AnnotationService.create_many
create_many(`annotations: Iterable[TM1py.Objects.Annotation.Annotation], **kwargs`) → requests.models.Response

**create an Annotation**
## Parameters:
|Parameter|Description|
|---|---|
|`annotations`|instances of TM1py.Annotation|

## AnnotationService.delete
delete(`annotation_id: str`, `**kwargs`) → requests.models.Response

**delete Annotation**
## Parameters:
|Parameter|Description|
|---|---|
|`annotation_id`|string, the id of the annotation|

## AnnotationService.get
get(`annotation_id: str`, `**kwargs`) → TM1py.Objects.Annotation.Annotation

**get an annotation from any cube through its unique id**
## Parameters:
|Parameter|Description|
|---|---|
|`annotation_id`|String, the id of the annotation|

## AnnotationService.get_all
get_all(`cube_name: str`, `**kwargs`) → List[TM1py.Objects.Annotation.Annotation]

**get all annotations from given cube as a List.**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`||

## AnnotationService.update
update(`annotation: TM1py.Objects.Annotation.Annotation`, `**kwargs`) → requests.models.Response

**update Annotation.**
updateable attributes: commentValue  
## Parameters:
|Parameter|Description|
|---|---|
|`annotation`|instance of TM1py.Annotation|


## ApplicationService
class TM1py.ApplicationService(`tm1_rest: module 'TM1py.Services.RestService' from '/home/docs/checkouts/readthedocs.org/user_builds/tm1py/checkouts/latest/TM1py/Services/RestService.py'`)

**Service to Read and Write TM1 Applications**
## ApplicationService.create
create(`application: Union[TM1py.Objects.Application.Application, TM1py.Objects.Application.DocumentApplication], private: bool = False, **kwargs`) → requests.models.Response

**Create Planning Analytics application**
## Parameters:
|Parameter|Description|
|---|---|
|`application`|instance of Application|
|`private`|boolean|
## Returns: 


## ApplicationService.create_document_from_file
create_document_from_file(`path_to_file: str`, `application_path: str`, `application_name: str`, `private: bool = False`, `**kwargs`) → requests.models.Response

**Create DocumentApplication in TM1 from local file**
## Parameters:
|Parameter|Description|
|---|---|
|`path_to_file`||
|`application_path`||
|`application_name`||
|`private`||
## Returns: 


## ApplicationService.delete
delete(`path: str, application_type: Union[str, TM1py.Objects.Application.ApplicationTypes], application_name: str, private: bool = False, **kwargs`) → requests.models.Response

**Delete Planning Analytics application reference**
## Parameters:
|Parameter|Description|
|---|---|
|`path`|path through folder structure to delete the applications entry. For instance: “Finance/Reports”|
|`application_type`|type of the to be deleted application entry|
|`application_name`|name of the to be deleted application entry|
|`private`|Access level of the to be deleted object|
## Returns: 


## ApplicationService.exists
exists(`path: str, application_type: Union[str, TM1py.Objects.Application.ApplicationTypes], name: str, private: bool = False, **kwargs`) → bool

**Check if application exists**
## Parameters:
|Parameter|Description|
|---|---|
|`path`||
|`application_type`||
|`name`||
|`private`||
## Returns: 


## ApplicationService.get
get(`path: str, application_type: Union[str, TM1py.Objects.Application.ApplicationTypes], name: str, private: bool = False, **kwargs`) → TM1py.Objects.Application.Application

**Retrieve Planning Analytics Application**
## Parameters:
|Parameter|Description|
|---|---|
|`path`|path with forward slashes|
|`application_type`|str or ApplicationType from Enum|
|`name`||
|`private`||
## Returns: 


## ApplicationService.get_document
get_document(`path: str`, `name: str`, `private: bool = False`, `**kwargs`) → TM1py.Objects.Application.DocumentApplication

**Get Excel Application from TM1 Server in binary format. Can be dumped to file.**
## Parameters:
|Parameter|Description|
|---|---|
|`path`|path through folder structure to application. For instance: “Finance/P&amp;L.xlsx”|
|`name`|name of the application|
|`private`|boolean|
## Returns: 
Return DocumentApplication

## ApplicationService.rename
rename(`path: str, application_type: Union[str, TM1py.Objects.Application.ApplicationTypes], application_name: str, new_application_name: str, private: bool = False, **kwargs`)

## ApplicationService.update
update(`application: Union[TM1py.Objects.Application.Application, TM1py.Objects.Application.DocumentApplication], private: bool = False, **kwargs`) → requests.models.Response

**Update Planning Analytics application**
## Parameters:
|Parameter|Description|
|---|---|
|`application`|instance of Application|
|`private`|boolean|
## Returns: 


## ApplicationService.update_document_from_file
update_document_from_file(`path_to_file: str`, `application_path: str`, `application_name: str`, `private: bool = False`, `**kwargs`) → requests.models.Response

**Update DocumentApplication in TM1 from local file**
## Parameters:
|Parameter|Description|
|---|---|
|`path_to_file`||
|`application_path`||
|`application_name`||
|`private`||
## Returns: 


## ApplicationService.update_or_create_document_from_file
update_or_create_document_from_file(`path: str`, `name: str`, `path_to_file: str`, `private: bool = False`, `**kwargs`) → requests.models.Response

**Update or create application from file**
## Parameters:
|Parameter|Description|
|---|---|
|`path`|application path on server, i.e. ‘Finance/Reports’|
|`name`|name of the application on server, i.e. ‘Flash.xlsx’|
|`path_to_file`|full local file path of file, i.e. ‘C:UsersUserFlash.xslx’|
|`private`|access level of the object|
## Returns: 
Response


## CellService
class TM1py.CellService(`tm1_rest: TM1py.Services.RestService.RestService`)

**Service to handle Read and Write operations to TM1 cubes**
## CellService.activate_transactionlog
activate_transactionlog(`*args`, `**kwargs`) → requests.models.Response

**Activate Transactionlog for one or many cubes**
## Parameters:
|Parameter|Description|
|---|---|
|`args`|one or many cube names|
## Returns:</th><td class="field-body">
## CellService.begin_changeset
begin_changeset() → str

**begin a change set**
## Returns:</th><td class="field-body">Change set ID
## CellService.check_cell_feeders
check_cell_feeders(`cube_name: str, elements: Union[Iterable[T_co], str], dimensions: Iterable[str] = None, sandbox_name: str = None, **kwargs`) → Dict[KT, VT]

**Check feeders**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`|name of the target cube|
|`elements`||
<dl class="docutils">
<dt>string “Hierarchy1::Element1 &amp;&amp; Hierarchy2::Element4, Element9, Element2”</dt>
<dd><ul class="first last simple">
<li>Dimensions are not specified! They are derived from the position.|
<li>The , separates the element-selections|
<li>If more than one hierarchy is selected per dimension &amp;&amp; splits the elementselections|
<li>If no Hierarchy is specified. Default Hierarchy will be addressed|
</dd>
</dl>
<p>or
Iterable [Element1, Element2, Element3]
:param dimensions: optional. Dimension names in their natural order. Will speed up the execution!
:param sandbox_name: str
Returns:
fed cell descriptor  

## CellService.clear
clear(`cube: str`, `**kwargs`)

**Takes the cube name and keyword argument pairs of dimensions and MDX expressions:**
<p><a href="#id1"><span class="problematic" id="id2">``</a>`
tm1.cells.clear(  
<blockquote>
<div>cube=”Sales”,
salesregion=”{[Sales Region].[Australia],[Sales Region].[New Zealand]}”,
product=”{[Product].[ABC]}”,
time=”{[Time].[2022].Children}”)</blockquote>
<p><a href="#id3"><span class="problematic" id="id4">``</a><a href="#id5"><span class="problematic" id="id6">`</a>  
<p>Make sure that the keyword argument names (e.g. product) map with the dimension names (e.g. Product) in the cube.
Spaces in the dimension name (e.g., “Sales Region”) must be omitted in the keyword (e.g. “salesregion”)  
## Parameters:
|Parameter|Description|
|---|---|
|`cube`|name of the cube|
|`kwargs`|keyword argument pairs of dimension names and mdx set expressions|
## Returns: 


## CellService.clear_spread
clear_spread(`cube: str, unique_element_names: Iterable[str], sandbox_name: str = None, **kwargs`) → requests.models.Response

**Execute clear spread**
:param cube: name of the cube
:param unique_element_names: target cell coordinates as unique element names (e.g. [“[d1].[c1]”,”[d2].[e3]”])
:param sandbox_name: str
Returns:
 

## CellService.clear_with_mdx
clear_with_mdx(`cube: str`, `mdx: str`, `sandbox_name: str = None`, `**kwargs`)

**clear a slice in a cube based on an MDX query.**
Function requires admin permissions, since TM1py uses an unbound TI with a <cite>ViewZeroOut</cite> statement.  
## Parameters:
|Parameter|Description|
|---|---|
|`cube`|name of the cube|
|`mdx`|a valid MDX query|
|`sandbox_name`|a valid existing sandbox for the current user|
|`kwargs`||
## Returns: 


## CellService.create_cellset
create_cellset(`mdx: str`, `sandbox_name: str = None`, `**kwargs`) → str

**Execute MDX in order to create cellset at server. return the cellset-id**
## Parameters:
|Parameter|Description|
|---|---|
|`mdx`|MDX Query, as string|
|`sandbox_name`|str|
## Returns: 


## CellService.create_cellset_from_view
create_cellset_from_view(`cube_name: str`, `view_name: str`, `private: bool`, `sandbox_name: str = None`, `**kwargs`) → str

**create cellset from a cube view. return the cellset-id**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`|String, name of the cube|
|`view_name`|String, name of the view|
|`private`|True (private) or False (public)|
|`kwargs`||
|`sandbox_name`|str|
## Returns: 


## CellService.deactivate_transactionlog
deactivate_transactionlog(`*args`, `**kwargs`) → requests.models.Response

**Deactivate Transactionlog for one or many cubes**
## Parameters:
|Parameter|Description|
|---|---|
|`args`|one or many cube names|
## Returns:</th><td class="field-body">
## CellService.delete_cellset
delete_cellset(`cellset_id: str`, `sandbox_name: str = None`, `**kwargs`) → requests.models.Response

**Delete a cellset**
## Parameters:
|Parameter|Description|
|---|---|
|`cellset_id`||
|`sandbox_name`|str|
## Returns: 


## CellService.drop_non_updateable_cells
drop_non_updateable_cells(`cells: Dict[KT, VT], cube_name: str, dimensions: List[str]`)

## CellService.end_changeset
end_changeset(`change_set: str`) → requests.models.Response

**end a change set**
## Returns:</th><td class="field-body">Change set ID
## CellService.execute_mdx
execute_mdx(`mdx: str`, `cell_properties: List[str] = None`, `top: int = None`, `skip_contexts: bool = False`, `skip: int = None`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `element_unique_names: bool = True`, `skip_cell_properties: bool = False`, `use_compact_json: bool = False`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveTuplesDict

**Execute MDX and return the cells with their properties**
## Parameters:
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
## Returns: 
content in sweet concise structure.

## CellService.execute_mdx_cellcount
execute_mdx_cellcount(`mdx: str`, `sandbox_name: str = None`, `**kwargs`) → int

**Execute MDX in order to understand how many cells are in a cellset.**
Only return number of cells in the cellset. FAST!  
## Parameters:
|Parameter|Description|
|---|---|
|`mdx`|MDX Query, as string|
|`sandbox_name`|str|
## Returns: 
Number of Cells in the CellSet

## CellService.execute_mdx_csv
execute_mdx_csv(`mdx: str`, `top: int = None`, `skip: int = None`, `skip_zeros: bool = True`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `csv_dialect: Optional[csv.Dialect] = None`, `line_separator: str = '\r\n'`, `value_separator: str = '`, `'`, `sandbox_name: str = None`, `include_attributes: bool = False`, `use_iterative_json: bool = False`, `use_compact_json: bool = False`, `**kwargs`) → str

**Optimized for performance. Get csv string of coordinates and values.**
## Parameters:
|Parameter|Description|
|---|---|
|`mdx`|Valid MDX Query|
|`top`|Int, number of cells to return (counting from top)|
|`skip`|Int, number of cells to skip (counting from top)|
|`skip_zeros`|skip zeros in cellset (irrespective of zero suppression in MDX / view)|
|`skip_consolidated_cells`|skip consolidated cells in cellset|
|`skip_rule_derived_cells`|skip rule derived cells in cellset|
|`csv_dialect`|provide all csv output settings through standard library csv.Dialect
If not provided dialect is created based on line_separator and value_separator arguments.|
|`line_separator`||
|`value_separator`||
|`sandbox_name`|str|
|`include_attributes`|include attribute columns|
|`use_iterative_json`|use iterative json parsing to reduce memory consumption significantly.|
<p>Comes at a cost of 3-5% performance.
:param use_compact_json: bool
Returns:
String  

## CellService.execute_mdx_dataframe
execute_mdx_dataframe(`mdx: str`, `top: int = None`, `skip: int = None`, `skip_zeros: bool = True`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `include_attributes: bool = False`, `use_iterative_json: bool = False`, `use_compact_json: bool = False`, `**kwargs`) → pandas.core.frame.DataFrame

**Optimized for performance. Get Pandas DataFrame from MDX Query.**
<p>Takes all arguments from the pandas.read_csv method:
<a class="reference external" href="https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html">https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html</a>  
## Parameters:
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
|`use_iterative_json`|use iterative json parsing to reduce memory consumption significantly.|
<p>Comes at a cost of 3-5% performance.
:param use_compact_json: bool
Returns:
Pandas Dataframe  

## CellService.execute_mdx_dataframe_pivot
execute_mdx_dataframe_pivot(`mdx: str`, `dropna: bool = False`, `fill_value: bool = None`, `sandbox_name: str = None`) → pandas.core.frame.DataFrame

**Execute MDX Query to get a pandas pivot data frame in the shape as specified in the Query**
## Parameters:
|Parameter|Description|
|---|---|
|`mdx`||
|`dropna`||
|`fill_value`||
|`sandbox_name`|str|
## Returns: 


## CellService.execute_mdx_dataframe_shaped
execute_mdx_dataframe_shaped(`mdx: str`, `sandbox_name: str = None`, `display_attribute: bool = False`, `**kwargs`) → pandas.core.frame.DataFrame

**Retrieves data from cube in the shape of the query.**
Dimensions on rows can be stacked. One dimension must be placed on columns. Title selections are ignored.  
## Parameters:
|Parameter|Description|
|---|---|
|`mdx`||
|`sandbox_name`|str|
|`display_attribute`|bool, show element name or first attribute from MDX PROPERTIES clause|
|`kwargs`||
## Returns: 


## CellService.execute_mdx_elements_value_dict
execute_mdx_elements_value_dict(`mdx: str`, `top: int = None`, `skip: int = None`, `skip_zeros: bool = True`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `element_separator: str = '|'`, `sandbox_name: str = None`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveDict

**Optimized for performance. Get Dict from MDX Query.**
:param mdx: Valid MDX Query
:param top: Int, number of cells to return (counting from top)
:param skip: Int, number of cells to skip (counting from top)
:param skip_zeros: skip zeros in cellset (irrespective of zero suppression in MDX / view)
:param skip_consolidated_cells: skip consolidated cells in cellset
:param skip_rule_derived_cells: skip rule derived cells in cellset
:param element_separator: separator for the dimension element combination
:param sandbox_name: str
Returns:
CaseAndSpaceInsensitiveDict {‘2020|Jan|Sales’: 2000, ‘2020|Feb|Sales’: 3000}  

## CellService.execute_mdx_raw
execute_mdx_raw(`mdx: str`, `cell_properties: Iterable[str] = None`, `elem_properties: Iterable[str] = None`, `member_properties: Iterable[str] = None`, `top: int = None`, `skip_contexts: bool = False`, `skip: int = None`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `include_hierarchies: bool = False`, `use_compact_json: bool = False`, `**kwargs`) → Dict[KT, VT]

**Execute MDX and return the raw data from TM1**
## Parameters:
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
## Returns: 
Raw format from TM1.

## CellService.execute_mdx_rows_and_values
execute_mdx_rows_and_values(`mdx: str`, `element_unique_names: bool = True`, `sandbox_name: str = None`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveTuplesDict

**Execute MDX and retrieve row element names and values in a case and space insensitive dictionary**
## Parameters:
|Parameter|Description|
|---|---|
|`mdx`||
|`element_unique_names`||
|`sandbox_name`|str|
|`kwargs`||
## Returns: 


## CellService.execute_mdx_rows_and_values_string_set
execute_mdx_rows_and_values_string_set(`mdx: str`, `exclude_empty_cells: bool = True`, `sandbox_name: str = None`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveSet

**Retrieve row element names and <strong>string</strong> cell values in a case and space insensitive set**
## Parameters:
|Parameter|Description|
|---|---|
|`exclude_empty_cells`||
|`mdx`||
|`sandbox_name`|str|
## Returns: 


## CellService.execute_mdx_ui_array
execute_mdx_ui_array(`mdx: str`, `elem_properties: Iterable[str] = None`, `member_properties: Iterable[str] = None`, `value_precision: int = 2`, `top: int = None`, `skip: int = None`, `sandbox_name: str = None`, `use_compact_json: bool = False`, `**kwargs`)

**Useful for grids or charting libraries that want an array of cell values per row.**
Returns 3-dimensional cell structure for tabbed grids or multiple charts.
Rows and pages are dicts, addressable by their name. Proper order of rows can be obtained in headers[1]
Example ‘cells’ return format:  
<blockquote>
<div><dl class="docutils">
<dt>‘cells’: {</dt>
<dd><dl class="first last docutils">
<dt>‘10100’: {</dt>
<dd><dl class="first last docutils">
<dt>‘Net Operating Income’: [ 19832724.72429739,</dt>
<dd>20365654.788303416,
20729201.329183243,
20480205.20121749],</dd>
<dt>‘Revenue’: [ 28981046.50724231,</dt>
<dd>29512482.207418434,
29913730.038971487,
29563345.9542385]},</dd>
</dl>
</dd>
<dt>‘10200’: {</dt>
<dd><dl class="first last docutils">
<dt>‘Net Operating Income’: [ 9853293.623709997,</dt>
<dd>10277650.763958748,
10466934.096533755,
10333095.839474997],</dd>
<dt>‘Revenue’: [ 13888143.710000003,</dt>
<dd>14300216.43,
14502421.63,
14321501.940000001]}</dd>
</dl>
</dd>
</dl>
</dd>
</dl>
<p>},  
</blockquote>
## Parameters:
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
## Returns: 
dict :{ titles: [], headers: [axis][], cells:{ Page0:{ Row0:{ [row values], Row1: [], …}, …}, …}}

## CellService.execute_mdx_ui_dygraph
execute_mdx_ui_dygraph(`mdx: str`, `elem_properties: Iterable[str] = None`, `member_properties: Iterable[str] = None`, `value_precision: int = 2`, `top: int = None`, `skip: int = None`, `sandbox_name: str = None`, `use_compact_json: bool = False`, `**kwargs`) → Dict[KT, VT]

**Execute MDX get dygraph dictionary**
Useful for grids or charting libraries that want an array of cell values per column
Returns 3-dimensional cell structure for tabbed grids or multiple charts
Example ‘cells’ return format:  
<blockquote>
<div><dl class="docutils">
<dt>‘cells’: {</dt>
<dd><dl class="first last docutils">
<dt>‘10100’: [</dt>
<dd>[‘Q1-2004’, 28981046.50724231, 19832724.72429739],
[‘Q2-2004’, 29512482.207418434, 20365654.788303416],
[‘Q3-2004’, 29913730.038971487, 20729201.329183243],
[‘Q4-2004’, 29563345.9542385, 20480205.20121749]],</dd>
<dt>‘10200’: [</dt>
<dd>[‘Q1-2004’, 13888143.710000003, 9853293.623709997],
[‘Q2-2004’, 14300216.43, 10277650.763958748],
[‘Q3-2004’, 14502421.63, 10466934.096533755],
[‘Q4-2004’, 14321501.940000001, 10333095.839474997]]</dd>
</dl>
</dd>
</dl>
<p>},  
</blockquote>
## Parameters:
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
## Returns: 
dict: { titles: [], headers: [axis][], cells: { Page0: [ [column name, column values], [], … ], …}}

## CellService.execute_mdx_values
execute_mdx_values(`mdx: str`, `sandbox_name: str = None`, `use_compact_json: bool = False`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `**kwargs`) → List[Union[str, float]]

**Optimized for performance. Query only raw cell values.**
Coordinates are omitted !  
## Parameters:
|Parameter|Description|
|---|---|
|`mdx`|a valid MDX Query|
|`sandbox_name`|str|
|`use_compact_json`|bool|
|`skip_zeros`|bool|
|`skip_consolidated_cells`|bool|
|`skip_rule_derived_cells`|bool|
## Returns: 
List of cell values

## CellService.execute_unbound_process
execute_unbound_process(`process: TM1py.Objects.Process.Process`, `**kwargs`) → Tuple[bool, str, str]

## CellService.execute_view
execute_view(`cube_name: str`, `view_name: str`, `private: bool = False`, `cell_properties: Iterable[str] = None`, `top: int = None`, `skip_contexts: bool = False`, `skip: int = None`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `element_unique_names: bool = True`, `skip_cell_properties: bool = False`, `use_compact_json: bool = False`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveTuplesDict

<dd><dl class="docutils">
<dt>get view content as dictionary with sweet and concise structure.</dt>
<dd>Works on NativeView and MDXView !</dd>
</dl>
## Parameters:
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
## Returns: 
Dictionary : {([dim1].[elem1], [dim2][elem6]): {‘Value’:3127.312, ‘Ordinal’:12}   ….  }

## CellService.execute_view_cellcount
execute_view_cellcount(`cube_name: str`, `view_name: str`, `private: bool = False`, `sandbox_name: str = None`, `**kwargs`) → int

**Execute cube view in order to understand how many cells are in a cellset.**
Only return number of cells in the cellset. FAST!  
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`|String, name of the cube|
|`view_name`|String, name of the view|
|`private`|True (private) or False (public)|
|`sandbox_name`|str|
## Returns: 


## CellService.execute_view_csv
execute_view_csv(`cube_name: str`, `view_name: str`, `private: bool = False`, `top: int = None`, `skip: int = None`, `skip_zeros: bool = True`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `csv_dialect: Optional[csv.Dialect] = None`, `line_separator: str = '\r\n'`, `value_separator: str = '`, `'`, `sandbox_name: str = None`, `use_iterative_json: bool = False`, `use_compact_json: bool = False`, `**kwargs`) → str

**Optimized for performance. Get csv string of coordinates and values.**
## Parameters:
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
|`csv_dialect`|provide all csv output settings through standard library csv.Dialect
If not provided dialect is created based on line_separator and value_separator arguments.|
|`line_separator`||
|`value_separator`||
|`sandbox_name`|str|
|`use_iterative_json`|use iterative json parsing to reduce memory consumption significantly.|
<p>Comes at a cost of 3-5% performance.
:param use_compact_json: bool
Returns:
String  

## CellService.execute_view_dataframe
execute_view_dataframe(`cube_name: str`, `view_name: str`, `private: bool = False`, `top: int = None`, `skip: int = None`, `skip_zeros: bool = True`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `use_iterative_json: bool = False`, `**kwargs`) → pandas.core.frame.DataFrame

**Optimized for performance. Get Pandas DataFrame from an existing Cube View**
Context dimensions are omitted in the resulting Dataframe !
Cells with Zero/null are omitted !  
<p>Takes all arguments from the pandas.read_csv method:
<a class="reference external" href="https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html">https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html</a>  
## Parameters:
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
|`use_iterative_json`|use iterative json parsing to reduce memory consumption significantly.|
<p>Comes at a cost of 3-5% performance.
Returns:
Pandas Dataframe  

## CellService.execute_view_dataframe_pivot
execute_view_dataframe_pivot(`cube_name: str`, `view_name: str`, `private: bool = False`, `dropna: bool = False`, `fill_value: bool = None`, `sandbox_name: str = None`, `**kwargs`) → pandas.core.frame.DataFrame

**Execute a cube view to get a pandas pivot dataframe, in the shape of the cube view**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`|String, name of the cube|
|`view_name`|String, name of the view|
|`private`|True (private) or False (public)|
|`dropna`||
|`fill_value`||
|`sandbox_name`|str|
## Returns: 


## CellService.execute_view_dataframe_shaped
execute_view_dataframe_shaped(`cube_name: str`, `view_name: str`, `private: bool = False`, `sandbox_name: str = None`, `**kwargs`) → pandas.core.frame.DataFrame

**Retrieves data from cube in the shape of the query.**
Dimensions on rows can be stacked. One dimension must be placed on columns. Title selections are ignored.  
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`||
|`view_name`||
|`private`||
|`sandbox_name`|str|
|`kwargs`||
## Returns: 


## CellService.execute_view_elements_value_dict
execute_view_elements_value_dict(`cube_name: str`, `view_name: str`, `private: bool = False`, `top: int = None`, `skip: int = None`, `skip_zeros: bool = True`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `element_separator: str = '|'`, `sandbox_name: str = None`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveDict

**Optimized for performance. Get a Dict(tuple, value) from an existing Cube View**
Context dimensions are omitted in the resulting Dataframe !
Cells with Zero/null are omitted by default, but still configurable!  
## Parameters:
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
## Returns: 
CaseAndSpaceInsensitiveDict {‘2020|Jan|Sales’: 2000, ‘2020|Feb|Sales’: 3000}

## CellService.execute_view_raw
execute_view_raw(`cube_name: str`, `view_name: str`, `private: bool = False`, `cell_properties: Iterable[str] = None`, `elem_properties: Iterable[str] = None`, `member_properties: Iterable[str] = None`, `top: int = None`, `skip_contexts: bool = False`, `skip: int = None`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `use_compact_json: bool = False`, `**kwargs`) → Dict[KT, VT]

**Execute a cube view and return the raw data from TM1**
## Parameters:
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
## Returns: 
Raw format from TM1.

## CellService.execute_view_rows_and_values
execute_view_rows_and_values(`cube_name: str`, `view_name: str`, `private: bool = False`, `element_unique_names: bool = True`, `sandbox_name: str = None`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveTuplesDict

**Execute cube view and retrieve row element names and values in a case and space insensitive dictionary**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`|String, name of the cube|
|`view_name`|String, name of the view|
|`private`|True (private) or False (public)|
|`element_unique_names`||
|`sandbox_name`|str|
|`kwargs`||
## Returns: 


## CellService.execute_view_rows_and_values_string_set
execute_view_rows_and_values_string_set(`cube_name: str`, `view_name: str`, `private: bool = False`, `exclude_empty_cells: bool = True`, `sandbox_name: str = None`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveSet

**Retrieve row element names and <strong>string</strong> cell values in a case and space insensitive set**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`|String, name of the cube|
|`view_name`|String, name of the view|
|`private`|True (private) or False (public)|
|`exclude_empty_cells`||
|`sandbox_name`|str|
## Returns: 


## CellService.execute_view_ui_array
execute_view_ui_array(`cube_name: str`, `view_name: str`, `private: bool = False`, `elem_properties: Iterable[str] = None`, `member_properties: Iterable[str] = None`, `value_precision: int = 2`, `top: int = None`, `skip: int = None`, `sandbox_name: str = None`, `use_compact_json: bool = False`, `**kwargs`)

**Useful for grids or charting libraries that want an array of cell values per row.**
Returns 3-dimensional cell structure for tabbed grids or multiple charts.
Rows and pages are dicts, addressable by their name. Proper order of rows can be obtained in headers[1]
Example ‘cells’ return format:  
<blockquote>
<div><dl class="docutils">
<dt>‘cells’: {</dt>
<dd><dl class="first last docutils">
<dt>‘10100’: {</dt>
<dd><dl class="first last docutils">
<dt>‘Net Operating Income’: [ 19832724.72429739,</dt>
<dd>20365654.788303416,
20729201.329183243,
20480205.20121749],</dd>
<dt>‘Revenue’: [ 28981046.50724231,</dt>
<dd>29512482.207418434,
29913730.038971487,
29563345.9542385]},</dd>
</dl>
</dd>
<dt>‘10200’: {</dt>
<dd><dl class="first last docutils">
<dt>‘Net Operating Income’: [ 9853293.623709997,</dt>
<dd>10277650.763958748,
10466934.096533755,
10333095.839474997],</dd>
<dt>‘Revenue’: [ 13888143.710000003,</dt>
<dd>14300216.43,
14502421.63,
14321501.940000001]}</dd>
</dl>
</dd>
</dl>
</dd>
</dl>
<p>},  
</blockquote>
## Parameters:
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
## Returns: 
dict :{ titles: [], headers: [axis][], cells:{ Page0:{ Row0: {[row values], Row1: [], …}, …}, …}}

## CellService.execute_view_ui_dygraph
execute_view_ui_dygraph(`cube_name: str`, `view_name: str`, `private: bool = False`, `elem_properties: Iterable[str] = None`, `member_properties: Iterable[str] = None`, `value_precision: int = 2`, `top: int = None`, `skip: int = None`, `sandbox_name: str = None`, `use_compact_json: bool = False`, `**kwargs`)

**Useful for grids or charting libraries that want an array of cell values per row.**
Returns 3-dimensional cell structure for tabbed grids or multiple charts.
Rows and pages are dicts, addressable by their name. Proper order of rows can be obtained in headers[1]
Example ‘cells’ return format:  
<blockquote>
<div><dl class="docutils">
<dt>‘cells’: {</dt>
<dd><dl class="first last docutils">
<dt>‘10100’: {</dt>
<dd><dl class="first last docutils">
<dt>‘Net Operating Income’: [ 19832724.72429739,</dt>
<dd>20365654.788303416,
20729201.329183243,
20480205.20121749],</dd>
<dt>‘Revenue’: [ 28981046.50724231,</dt>
<dd>29512482.207418434,
29913730.038971487,
29563345.9542385]},</dd>
</dl>
</dd>
<dt>‘10200’: {</dt>
<dd><dl class="first last docutils">
<dt>‘Net Operating Income’: [ 9853293.623709997,</dt>
<dd>10277650.763958748,
10466934.096533755,
10333095.839474997],</dd>
<dt>‘Revenue’: [ 13888143.710000003,</dt>
<dd>14300216.43,
14502421.63,
14321501.940000001]}</dd>
</dl>
</dd>
</dl>
</dd>
</dl>
<p>},  
</blockquote>
## Parameters:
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
## Returns: 


## CellService.execute_view_values
execute_view_values(`cube_name: str`, `view_name: str`, `private: bool = False`, `sandbox_name: str = None`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `use_compact_json: bool = False`, `**kwargs`) → List[Union[str, float]]

**Execute view and retrieve only the cell values**
## Parameters:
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
## Returns: 


## CellService.extract_cellset
extract_cellset(`cellset_id: str`, `cell_properties: Iterable[str] = None`, `top: int = None`, `skip: int = None`, `delete_cellset: bool = True`, `skip_contexts: bool = False`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `element_unique_names: bool = True`, `skip_cell_properties: bool = False`, `use_compact_json: bool = False`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveTuplesDict

**Execute cellset and return the cells with their properties**
## Parameters:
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
## Returns: 
Content in sweet concise strcuture.

## CellService.extract_cellset_cellcount
extract_cellset_cellcount(`cellset_id: str`, `sandbox_name: str = None`, `**kwargs`) → int

**Retrieve number of cells in the cellset**
## Parameters:
|Parameter|Description|
|---|---|
|`cellset_id`||
|`sandbox_name`|str|
|`kwargs`||
## Returns: 


## CellService.extract_cellset_cells_raw
extract_cellset_cells_raw(`cellset_id: str`, `cell_properties: Iterable[str] = None`, `top: int = None`, `skip: int = None`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `**kwargs`)

## CellService.extract_cellset_composition
extract_cellset_composition(`cellset_id: str`, `sandbox_name: str = None`, `**kwargs`)

**Retrieve composition of dimensions on the axes in the cellset**
## Parameters:
|Parameter|Description|
|---|---|
|`cellset_id`||
|`kwargs`||
|`sandbox_name`|str|
## Returns: 


## CellService.extract_cellset_csv
extract_cellset_csv(`cellset_id: str`, `top: int = None`, `skip: int = None`, `skip_zeros: bool = True`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `csv_dialect: Optional[csv.Dialect] = None`, `line_separator: str = '\r\n'`, `value_separator: str = '`, `'`, `sandbox_name: str = None`, `include_attributes: bool = False`, `use_compact_json: bool = False`, `include_headers: bool = True`, `**kwargs`) → str

**Execute cellset and return only the ‘Content’, in csv format**
## Parameters:
|Parameter|Description|
|---|---|
|`cellset_id`|String; ID of existing cellset|
|`top`|Int, number of cells to return (counting from top)|
|`skip`|Int, number of cells to skip (counting from top)|
|`skip_zeros`|skip zeros in cellset (irrespective of zero suppression in MDX / view)|
|`skip_consolidated_cells`|skip consolidated cells in cellset|
|`skip_rule_derived_cells`|skip rule derived cells in cellset|
|`csv_dialect`|provide all csv output settings through standard library csv.Dialect
If not provided dialect is created based on line_separator and value_separator arguments.|
|`line_separator`||
<p>:param value_separator
:param sandbox_name: str
:param include_attributes: include attribute columns
:param use_compact_json: bool
:param include_headers: bool
Returns:
Raw format from TM1.  

## CellService.extract_cellset_csv_iter_json
extract_cellset_csv_iter_json(`cellset_id: str`, `top: int = None`, `skip: int = None`, `skip_zeros: bool = True`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `csv_dialect: Optional[csv.Dialect] = None`, `line_separator: str = '\r\n'`, `value_separator: str = '`, `'`, `sandbox_name: str = None`, `include_attributes: bool = False`, `**kwargs`) → str

**Execute cellset and return only the ‘Content’, in csv format**
## Parameters:
|Parameter|Description|
|---|---|
|`cellset_id`|String; ID of existing cellset|
|`top`|Int, number of cells to return (counting from top)|
|`skip`|Int, number of cells to skip (counting from top)|
|`skip_zeros`|skip zeros in cellset (irrespective of zero suppression in MDX / view)|
|`skip_consolidated_cells`|skip consolidated cells in cellset|
|`skip_rule_derived_cells`|skip rule derived cells in cellset|
|`csv_dialect`|provide all csv output settings through standard library csv.Dialect
If not provided dialect is created based on line_separator and value_separator arguments.|
|`line_separator`||
<p>:param value_separator
:param sandbox_name: str
:param include_attributes: boolean
Returns:
Raw format from TM1.  

## CellService.extract_cellset_dataframe
extract_cellset_dataframe(`cellset_id: str`, `top: int = None`, `skip: int = None`, `skip_zeros: bool = True`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `include_attributes: bool = False`, `use_iterative_json: bool = False`, `use_compact_json: bool = False`, `**kwargs`) → pandas.core.frame.DataFrame

**Build pandas data frame from cellset_id**
## Parameters:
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
|`use_iterative_json`|use iterative json parsing to reduce memory consumption significantly.|
<p>Comes at a cost of 3-5% performance.
:param use_compact_json: bool
:param kwargs:
Returns:
 

## CellService.extract_cellset_dataframe_pivot
extract_cellset_dataframe_pivot(`cellset_id: str`, `dropna: bool = False`, `fill_value: bool = False`, `sandbox_name: str = None`, `use_compact_json: bool = False`, `**kwargs`) → pandas.core.frame.DataFrame

**Extract a pivot table (pandas dataframe) from a cellset in TM1**
## Parameters:
|Parameter|Description|
|---|---|
|`cellset_id`||
|`dropna`||
|`fill_value`||
|`kwargs`||
|`sandbox_name`|str|
|`use_compact_json`|bool|
## Returns: 


## CellService.extract_cellset_dataframe_shaped
extract_cellset_dataframe_shaped(`cellset_id: str`, `sandbox_name: str = None`, `display_attribute: bool = False`, `**kwargs`) → pandas.core.frame.DataFrame

**Retrieves data from cellset in the shape of the query.**
Dimensions on rows can be stacked. One dimension must be placed on columns. Title selections are ignored.  
<p>:param cellset_id
:param sandbox_name: str
:param display_attribute: bool, show element name or first attribute from MDX PROPERTIES clause  

## CellService.extract_cellset_metadata_raw
extract_cellset_metadata_raw(`cellset_id: str`, `elem_properties: Iterable[str] = None`, `member_properties: Iterable[str] = None`, `top: int = None`, `skip: int = None`, `skip_contexts: bool = False`, `include_hierarchies: bool = False`, `sandbox_name: str = None`, `**kwargs`)

## CellService.extract_cellset_raw
extract_cellset_raw(`cellset_id: str`, `cell_properties: Iterable[str] = None`, `elem_properties: Iterable[str] = None`, `member_properties: Iterable[str] = None`, `top: int = None`, `skip: int = None`, `skip_contexts: bool = False`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `include_hierarchies: bool = False`, `use_compact_json: bool = False`, `**kwargs`) → Dict[KT, VT]

**Extract full cellset data and return the raw data from TM1**
## Parameters:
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
## Returns: 
Raw format from TM1.

## CellService.extract_cellset_raw_response
extract_cellset_raw_response(`cellset_id: str`, `cell_properties: Iterable[str] = None`, `elem_properties: Iterable[str] = None`, `member_properties: Iterable[str] = None`, `top: int = None`, `skip: int = None`, `skip_contexts: bool = False`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `include_hierarchies: bool = False`, `**kwargs`) → requests.models.Response

**Extract full cellset data and return the raw data from TM1**
## Parameters:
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
## Returns: 
Raw format from TM1.

## CellService.extract_cellset_rows_and_values
extract_cellset_rows_and_values(`cellset_id: str`, `element_unique_names: bool = True`, `sandbox_name: str = None`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveTuplesDict

**Retrieve row element names and values in a case and space insensitive dictionary**
## Parameters:
|Parameter|Description|
|---|---|
|`cellset_id`||
|`element_unique_names`||
|`kwargs`||
|`sandbox_name`|str|
## Returns: 


## CellService.extract_cellset_values
extract_cellset_values(`cellset_id: str`, `sandbox_name: str = None`, `use_compact_json: bool = False`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `**kwargs`) → List[Union[str, float]]

**Extract cellset data and return only the cells and values**
## Parameters:
|Parameter|Description|
|---|---|
|`cellset_id`|String; ID of existing cellset|
|`sandbox_name`|str|
|`use_compact_json`|bool|
|`skip_zeros`|bool|
|`skip_consolidated_cells`|bool|
|`skip_rule_derived_cells`|bool|
## Returns: 
Raw format from TM1.

## CellService.generate_enable_sandbox_ti
generate_enable_sandbox_ti(`sandbox_name`)

## CellService.get_cellset_cells_count
get_cellset_cells_count(`mdx: str`) → int

**Execute MDX in order to understand how many cells are in a cellset**
## Parameters:
|Parameter|Description|
|---|---|
|`mdx`|MDX Query, as string|
## Returns:</th><td class="field-body">Number of Cells in the CellSet
## CellService.get_cube_service
get_cube_service()

## CellService.get_dimension_names_for_writing
get_dimension_names_for_writing(`cube_name: str`, `**kwargs`) → List[str]

**Get dimensions of a cube. Skip sandbox dimension**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`||
|`kwargs`||
## Returns: 


## CellService.get_element_service
get_element_service()

## CellService.get_elements_from_all_measure_hierarchies
get_elements_from_all_measure_hierarchies(`cube_name: str`) → Dict[str, str]

## CellService.get_error_log_file_content
get_error_log_file_content(`file_name: str`, `**kwargs`) → str

## CellService.get_value
get_value(`cube_name: str`, `element_string: str`, `dimensions: List[str] = None`, `sandbox_name: str = None`, `**kwargs`) → Union[str, float]

**Element_String describes the Dimension-Hierarchy-Element arrangement**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`|Name of the cube|
|`element_string`|“Hierarchy1::Element1 &amp;&amp; Hierarchy2::Element4, Element9, Element2”
- Dimensions are not specified! They are derived from the position.
- The , separates the element-selections
- If more than one hierarchy is selected per dimension &amp;&amp; splits the elementselections
- If no Hierarchy is specified. Default Hierarchy will be addressed|
|`dimensions`|List of dimension names in correct order|
|`sandbox_name`|str|
## Returns: 


## CellService.get_view_content
get_view_content(`cube_name: str`, `view_name: str`, `cell_properties: Iterable[str] = None`, `private: bool = False`, `top: int = None`)

## CellService.relative_proportional_spread
relative_proportional_spread(`value: float, cube: str, unique_element_names: Iterable[str], reference_unique_element_names: Iterable[str], reference_cube: str = None, sandbox_name: str = None, **kwargs`) → requests.models.Response

**Execute relative proportional spread**
## Parameters:
|Parameter|Description|
|---|---|
|`value`|value to be spread|
|`cube`|name of the cube|
|`unique_element_names`|target cell coordinates as unique element names (e.g. [“[d1].[c1]”,”[d2].[e3]”])|
|`reference_cube`|name of the reference cube. Can be None|
|`reference_unique_element_names`|reference cell coordinates as unique element names|
|`sandbox_name`|str|
## Returns: 


## CellService.sandbox_exists
sandbox_exists(`sandbox_name`) → bool

## CellService.trace_cell_calculation
trace_cell_calculation(`cube_name: str, elements: Union[Iterable[T_co], str], dimensions: Iterable[str] = None, sandbox_name: str = None, depth: int = 1, **kwargs`) → Dict[KT, VT]

**Trace cell calculation at specified coordinates**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`|name of the target cube|
|`elements`||
<dl class="docutils">
<dt>string “Hierarchy1::Element1 &amp;&amp; Hierarchy2::Element4, Element9, Element2”</dt>
<dd><ul class="first last simple">
<li>Dimensions are not specified! They are derived from the position.|
<li>The , separates the element-selections|
<li>If more than one hierarchy is selected per dimension &amp;&amp; splits the elementselections|
<li>If no Hierarchy is specified. Default Hierarchy will be addressed|
</dd>
</dl>
<p>or
Iterable [Element1, Element2, Element3]
:param dimensions: optional. Dimension names in their natural order. Will speed up the execution!
:param sandbox_name: str
:param depth: optional. Depth of the component trace that will be returned. Deeper traces take longer
Returns:
trace json string  

## CellService.trace_cell_feeders
trace_cell_feeders(`cube_name: str, elements: Union[Iterable[T_co], str], dimensions: Iterable[str] = None, sandbox_name: str = None, **kwargs`) → Dict[KT, VT]

**Trace feeders from a cell**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`|name of the target cube|
|`elements`||
<dl class="docutils">
<dt>string “Hierarchy1::Element1 &amp;&amp; Hierarchy2::Element4, Element9, Element2”</dt>
<dd><ul class="first last simple">
<li>Dimensions are not specified! They are derived from the position.|
<li>The , separates the element-selections|
<li>If more than one hierarchy is selected per dimension &amp;&amp; splits the elementselections|
<li>If no Hierarchy is specified. Default Hierarchy will be addressed|
</dd>
</dl>
<p>or
Iterable [Element1, Element2, Element3]
:param dimensions: optional. Dimension names in their natural order. Will speed up the execution!
:param sandbox_name: str
Returns:
feeder trace  

## CellService.transaction_log_is_active
transaction_log_is_active(`cube_name: str`) → bool

## CellService.undo_changeset
undo_changeset(`changeset: str`) → requests.models.Response

**undo a changeset. Similar to rolling back transactions.**
## Returns:</th><td class="field-body">Change set ID
## CellService.update_cellset
update_cellset(`cellset_id: str, values: Iterable[T_co], sandbox_name: str = None, changeset: str = None, **kwargs`) → requests.models.Response

**Write values into cellset**
<p>Number of values must match the number of cells in the cellset  
## Parameters:
|Parameter|Description|
|---|---|
|`cellset_id`||
|`values`|iterable with Numeric and String values|
|`sandbox_name`|str|
|`changeset`||
## Returns: 


## CellService.write
write(`cube_name: str, cellset_as_dict: Dict[KT, VT], dimensions: Iterable[str] = None, increment: bool = False, deactivate_transaction_log: bool = False, reactivate_transaction_log: bool = False, sandbox_name: str = None, use_ti=False, use_changeset: bool = False, precision: int = None, skip_non_updateable: bool = False, measure_dimension_elements: Dict[KT, VT] = None, **kwargs`) → Optional[str]

**Write values to a cube**
<p>Same signature as <cite>write_values</cite> method, but faster since it uses <cite>write_values_through_cellset</cite>
behind the scenes.  
<p>Supports incrementing cell values through optional <cite>increment</cite> argument
Spreading through spreading shortcuts is not supported!  
## Parameters:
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
|`precision`|max precision when writhing through unbound process.|
<p>Necessary when dealing with large numbers to avoid “number too long” TI syntax error.
:param skip_non_updateable skip cells that are not updateable (e.g. rule derived or consolidated)
:param measure_dimension_elements: dictionary of measure elements and their types to improve
performance when <cite>use_ti</cite> is <cite>True</cite>.
When all written values are numeric you can pass a default dict with default key ‘Numeric’
Returns:
changeset or None  

## CellService.write_async
write_async(`cube_name: str, cells: Dict[KT, VT], slice_size: int, max_workers: int, dimensions: Iterable[str] = None, increment: bool = False, deactivate_transaction_log: bool = False, reactivate_transaction_log: bool = False, sandbox_name: str = None, precision: int = None, measure_dimension_elements: Dict[KT, VT] = None, **kwargs`) → Optional[str]

**Write asynchronously**
## Parameters:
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
|`precision`|max precision when writhing through unbound process.|
<p>Necessary to decrease when dealing with large numbers to avoid “number too long” TI syntax error.
:param measure_dimension_elements: dictionary of measure elements and their types to improve
performance when <cite>use_ti</cite> is <cite>True</cite>.
:param kwargs:
Returns:
 

## CellService.write_dataframe
write_dataframe(`cube_name: str`, `data: pandas.core.frame.DataFrame`, `dimensions: Iterable[str] = None`, `increment: bool = False`, `deactivate_transaction_log: bool = False`, `reactivate_transaction_log: bool = False`, `sandbox_name: str = None`, `use_ti: bool = False`, `use_changeset: bool = False`, `precision: int = None`, `skip_non_updateable: bool = False`, `measure_dimension_elements: Dict[KT`, `VT] = None`, `sum_numeric_duplicates: bool = True`, `**kwargs`) → str

**Function expects same shape as <cite>execute_mdx_dataframe</cite> returns.**
Column order must match dimensions in the target cube with an additional column for the values.
Column names are not relevant.
:param cube_name:
:param data: Pandas Data Frame
:param dimensions:
:param increment:
:param deactivate_transaction_log:
:param reactivate_transaction_log:
:param sandbox_name:
:param use_ti:
:param use_changeset: Enable ChangesetID: True or False
:param precision: max precision when writhing through unbound process.
Necessary when dealing with large numbers to avoid “number too long” TI syntax error.
:param skip_non_updateable skip cells that are not updateable (e.g. rule derived or consolidated)
:param measure_dimension_elements: dictionary of measure elements and their types to improve
performance when <cite>use_ti</cite> is <cite>True</cite>.
When all written values are numeric you can pass a default dict with default key ‘Numeric’
:sum_numeric_duplicates: Aggregate numerical values for duplicated intersections
Returns:
changeset or None  

## CellService.write_dataframe_async
write_dataframe_async(`cube_name: str`, `data: pandas.core.frame.DataFrame`, `slice_size_of_dataframe: int`, `max_workers: int`, `dimensions: Iterable[str] = None`, `increment: bool = False`, `sandbox_name: str = None`, `deactivate_transaction_log: bool = False`, `reactivate_transaction_log: bool = False`, `**kwargs`)

**Write DataFrame into a cube using unbound TI processes in a multi-threading way. Requires admin permissions.**
For a DataFrame with  1,000,000 rows, this function will at least save half of runtime compared with <cite>write_dataframe</cite> function.
Column order must match dimensions in the target cube with an additional column for the values.
Column names are not relevant.
:param cube_name:
:param data: Pandas Data Frame
:param slice_size_of_dataframe: Number of rows for each DataFrame slice, e.g. 10000
:param max_workers: Max number of threads, e.g. 14
:param dimensions:
:param increment: increment or update cell values. Defaults to False.
:param sandbox_name: name of the sandbox or None
:param deactivate_transaction_log:
:param reactivate_transaction_log:
Returns:
the Future’s result or raise exception.  

## CellService.write_through_cellset
write_through_cellset(`cube_name: str, cellset_as_dict: Dict[KT, VT], dimensions: Iterable[str] = None, increment: bool = False, deactivate_transaction_log: bool = False, reactivate_transaction_log: bool = False, sandbox_name: str = None, use_changeset: bool = False, skip_non_updateable: bool = False, **kwargs`) → str

## CellService.write_through_unbound_process
write_through_unbound_process(`cube_name: str, cellset_as_dict: Dict[KT, VT], increment: bool = False, sandbox_name: str = None, precision: int = None, skip_non_updateable: bool = False, measure_dimension_elements: Dict[KT, VT] = None, is_attribute_cube: bool = None, **kwargs`)

**Writes data back to TM1 via an unbound TI process**
:param cube_name: str
:param cellset_as_dict:
:param increment: increment or update cell values
:param sandbox_name: str
:param precision: max precision when writhing through unbound process.
:param skip_non_updateable skip cells that are not updateable (e.g. rule derived or consolidated)
:param measure_dimension_elements: pass dictionary of measure elements and their types to improve performance
When all written values are numeric you can pass a defaultdict with default key: ‘Numeric’
:param is_attribute_cube bool or None
:param kwargs:
Returns:
Success: bool, Messages: list, ChangeSet: None  

## CellService.write_value
write_value(`value: Union[str, float], cube_name: str, element_tuple: Iterable[T_co], dimensions: Iterable[str] = None, sandbox_name: str = None, **kwargs`) → requests.models.Response

**Write value into cube at specified coordinates**
## Parameters:
|Parameter|Description|
|---|---|
|`value`|the actual value|
|`cube_name`|name of the target cube|
|`element_tuple`|target coordinates|
|`dimensions`|optional. Dimension names in their natural order. Will speed up the execution!|
|`sandbox_name`|str|
## Returns: 
response

## CellService.write_values
write_values(`cube_name: str, cellset_as_dict: Dict[KT, VT], dimensions: Iterable[str] = None, sandbox_name: str = None, changeset: str = None, **kwargs`) → str

**Write values to a cube**
<p>For cellsets with  1000 cells look into <cite>write</cite> or <cite>write_values_through_cellset</cite>
Supports spreading shortcuts  
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`|name of the cube|
|`cellset_as_dict`|{(elem_a, elem_b, elem_c): 243, (elem_d, elem_e, elem_f) : 109}|
|`dimensions`|optional. Dimension names in their natural order. Will speed up the execution!|
|`sandbox_name`|str|
|`changeset`|str|
## Returns: 
Response

## CellService.write_values_through_cellset
write_values_through_cellset(`mdx: str, values: Iterable[T_co], increment: bool = False, sandbox_name: str = None, **kwargs`) → str

**Significantly faster than write_values function**
<p>Cellset gets created according to MDX Expression. For instance:
[[61, 29 ,13],
[42, 54, 15],
[17, 28, 81]]  
<p>Each value in the cellset can be addressed through its position: The ordinal integer value.
Ordinal-enumeration goes from top to bottom from left to right
Number 61 has Ordinal 0, 29 has Ordinal 1, etc.  
<p>The order of the iterable determines the insertion point in the cellset.
For instance:
[91, 85, 72, 68, 51, 42, 35, 28, 11]  
<p>would lead to:
[[91, 85 ,72],
[68, 51, 42],
[35, 28, 11]]  
<p>When writing large datasets into TM1 Cubes it can be convenient to call this function asynchronously.  
## Parameters:
|Parameter|Description|
|---|---|
|`mdx`|Valid MDX Expression.|
|`values`|List of values. The Order of the List/ Iterable determines the insertion point in the cellset.|
|`increment`|increment or update cells|
|`sandbox_name`|str|
## Returns: 
changeset: str


## ChoreService
class TM1py.ChoreService(`rest: TM1py.Services.RestService.RestService`)

**Service to handle Object Updates for TM1 Chores**
## ChoreService.activate
activate(`chore_name: str`, `**kwargs`) → requests.models.Response

**activate chore on TM1 Server**
:param chore_name:
Returns:
response  

## ChoreService.create
create(`chore: TM1py.Objects.Chore.Chore`, `**kwargs`) → requests.models.Response

**create a chore**
:param chore: instance of TM1py.Chore
Returns:
 

## ChoreService.deactivate
deactivate(`chore_name: str`, `**kwargs`) → requests.models.Response

**deactivate chore on TM1 Server**
:param chore_name:
Returns:
response  

## ChoreService.delete
delete(`chore_name: str`, `**kwargs`) → requests.models.Response

**delete chore in TM1**
:param chore_name:
Returns:
response  

## ChoreService.execute_chore
execute_chore(`chore_name: str`, `**kwargs`) → requests.models.Response

**Ask TM1 Server to execute a chore**
:param chore_name: String, name of the chore to be executed
Returns:
the response  

## ChoreService.exists
exists(`chore_name: str`, `**kwargs`) → bool

**Check if Chore exists**
## Parameters:
|Parameter|Description|
|---|---|
|`chore_name`||
## Returns:</th><td class="field-body">
## ChoreService.get
get(`chore_name: str`, `**kwargs`) → TM1py.Objects.Chore.Chore

**Get a chore from the TM1 Server**
:param chore_name:
Returns:
instance of TM1py.Chore  

## ChoreService.get_all
get_all(`**kwargs`) → List[TM1py.Objects.Chore.Chore]

**get a List of all Chores**
Returns:
List of TM1py.Chore  

## ChoreService.get_all_names
get_all_names(`**kwargs`) → List[str]

**get a List of all Chores**
Returns:
List of TM1py.Chore  

## ChoreService.search_for_parameter_value
search_for_parameter_value(`parameter_value: str`, `**kwargs`) → List[TM1py.Objects.Chore.Chore]

<dd><dl class="docutils">
<dt>Return chore details for any/all chores that have a specified value set in the chore parameter settings</dt>
<dd><a href="#id7"><span class="problematic" id="id8">*</a>this will NOT check the process parameter default, rather the defined parameter value saved in the chore</dd>
</dl>
## Parameters:
|Parameter|Description|
|---|---|
|`parameter_value`|string, will search wildcard for string in parameter value using Contains(string)|

## ChoreService.search_for_process_name
search_for_process_name(`process_name: str`, `**kwargs`) → List[TM1py.Objects.Chore.Chore]

**Return chore details for any/all chores that contain specified process name in tasks**
## Parameters:
|Parameter|Description|
|---|---|
|`process_name`|string, a valid ti process name; spaces will be elimniated|

## ChoreService.set_local_start_time
set_local_start_time(`chore_name: str`, `date_time: datetime.datetime`, `**kwargs`) → requests.models.Response

**Makes Server crash if chore is activated (10.2.2 FP6) :)**
:param chore_name:
:param date_time:
Returns:
 

## ChoreService.update
update(`chore: TM1py.Objects.Chore.Chore`, `**kwargs`)

**update chore on TM1 Server**
does not update: DST Sensitivity!
:param chore:
Returns:
 

## ChoreService.update_or_create
update_or_create(`chore: TM1py.Objects.Chore.Chore`, `**kwargs`) → requests.models.Response

<dl class="staticmethod">
## ChoreService.zfill_two
static `zfill_two(`number: int`) → str

**Pad an int with zeros on the left two create two digit string**
## Parameters:
|Parameter|Description|
|---|---|
|`number`||
## Returns:</th><td class="field-body">

## CubeService
class TM1py.CubeService(`rest: TM1py.Services.RestService.RestService`)

**Service to handle Object Updates for TM1 Cubes**
## CubeService.check_rules
check_rules(`cube_name: str`, `**kwargs`) → requests.models.Response

**Check rules syntax for existing cube on TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`|name of a cube|
## Returns:</th><td class="field-body">response
## CubeService.create
create(`cube: TM1py.Objects.Cube.Cube`, `**kwargs`) → requests.models.Response

**create new cube on TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`cube`|instance of TM1py.Cube|
## Returns:</th><td class="field-body">response
## CubeService.delete
delete(`cube_name: str`, `**kwargs`) → requests.models.Response

**Delete a cube in TM1**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`||
## Returns:</th><td class="field-body">response
## CubeService.exists
exists(`cube_name: str`, `**kwargs`) → bool

**Check if a cube exists. Return boolean.**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`||
## Returns:</th><td class="field-body">Boolean
## CubeService.get
get(`cube_name: str`, `**kwargs`) → TM1py.Objects.Cube.Cube

**get cube from TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`||
## Returns:</th><td class="field-body">instance of TM1py.Cube
## CubeService.get_all
get_all(`**kwargs`) → List[TM1py.Objects.Cube.Cube]

**get all cubes from TM1 Server as TM1py.Cube instances**
## Returns:</th><td class="field-body">List of TM1py.Cube instances
## CubeService.get_all_names
get_all_names(`skip_control_cubes: bool = False`, `**kwargs`) → List[str]

**Ask TM1 Server for list of all cube names**
## Returns:</th><td class="field-body">List of Strings
## CubeService.get_all_names_with_rules
get_all_names_with_rules(`skip_control_cubes: bool = False`, `**kwargs`) → List[str]

**Ask TM1 Server for list of all cube names that have rules**
## Returns:</th><td class="field-body">List of Strings
## CubeService.get_all_names_without_rules
get_all_names_without_rules(`skip_control_cubes: bool = False`, `**kwargs`) → List[str]

**Ask TM1 Server for list of all cube names that do not have rules**
:skip_control_cubes: bool, True will exclude control cubes from list
Returns:
List of Strings  

## CubeService.get_control_cubes
get_control_cubes(`**kwargs`) → List[TM1py.Objects.Cube.Cube]

**Get all Cubes with } prefix from TM1 Server as TM1py.Cube instances**
## Returns:</th><td class="field-body">List of TM1py.Cube instances
## CubeService.get_dimension_names
get_dimension_names(`cube_name: str`, `skip_sandbox_dimension: bool = True`, `**kwargs`) → List[str]

**get name of the dimensions of a cube in their correct order**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`||
|`skip_sandbox_dimension`||
## Returns: 
List : [dim1, dim2, dim3, etc.]

## CubeService.get_last_data_update
get_last_data_update(`cube_name: str`, `**kwargs`) → str

## CubeService.get_measure_dimension
get_measure_dimension(`cube_name: str`, `**kwargs`) → str

## CubeService.get_model_cubes
get_model_cubes(`**kwargs`) → List[TM1py.Objects.Cube.Cube]

**Get all Cubes without } prefix from TM1 Server as TM1py.Cube instances**
## Returns:</th><td class="field-body">List of TM1py.Cube instances
## CubeService.get_number_of_cubes
get_number_of_cubes(`skip_control_cubes: bool = False`, `**kwargs`) → int

**Ask TM1 Server for count of cubes**
## Returns:</th><td class="field-body">int, count
## CubeService.get_random_intersection
get_random_intersection(`cube_name: str`, `unique_names: bool = False`) → List[str]

**Get a random Intersection in a cube**
used mostly for regression testing.
Not optimized, in terms of performance. Function Loads ALL elements for EACH dim…  
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`||
|`unique_names`|unique names instead of plain element names|
## Returns: 
List of elements

## CubeService.get_storage_dimension_order
get_storage_dimension_order(`cube_name: str`, `**kwargs`) → List[str]

**Get the storage dimension order of a cube**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`||
## Returns:</th><td class="field-body">List of dimension names
## CubeService.load
load(`cube_name: str`, `**kwargs`) → requests.models.Response

**Load the cube into memory on the server**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`||
## Returns:</th><td class="field-body">
## CubeService.lock
lock(`cube_name: str`, `**kwargs`) → requests.models.Response

**Locks the cube to prevent any users from modifying it**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`||
## Returns:</th><td class="field-body">
## CubeService.search_for_dimension
search_for_dimension(`dimension_name: str`, `skip_control_cubes: bool = False`, `**kwargs`) → List[str]

**Ask TM1 Server for list of cube names that contain specific dimension**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`|string, valid dimension name (case insensitive)|
|`skip_control_cubes`|bool, True will exclude control cubes from result|

## CubeService.search_for_dimension_substring
search_for_dimension_substring(`substring: str`, `skip_control_cubes: bool = False`, `**kwargs`) → Dict[str, List[str]]

**Ask TM1 Server for a dictinary of cube names with the dimension whose name contains the substring**
## Parameters:
|Parameter|Description|
|---|---|
|`substring`|string to search for in dim name|
|`skip_control_cubes`|bool, True will exclude control cubes from result|

## CubeService.search_for_rule_substring
search_for_rule_substring(`substring: str`, `skip_control_cubes: bool = False`, `case_insensitive=True`, `space_insensitive=True`, `**kwargs`) → List[TM1py.Objects.Cube.Cube]

**get all cubes from TM1 Server as TM1py.Cube instances where rules for given cube contain specified substring**
## Parameters:
|Parameter|Description|
|---|---|
|`substring`|string to search for in rules|
|`skip_control_cubes`|bool, True will exclude control cubes from result|
|`case_insensitive`|case agnostic search|
|`space_insensitive`|space agnostic search|
## Returns: 
List of TM1py.Cube instances

## CubeService.unload
unload(`cube_name: str`, `**kwargs`) → requests.models.Response

**Unload the cube from memory**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`||
## Returns:</th><td class="field-body">
## CubeService.unlock
unlock(`cube_name: str`, `**kwargs`) → requests.models.Response

**Unlocks the cube to allow modifications**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`||
## Returns:</th><td class="field-body">
## CubeService.update
update(`cube: TM1py.Objects.Cube.Cube`, `**kwargs`) → requests.models.Response

**Update existing cube on TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`cube`|instance of TM1py.Cube|
## Returns:</th><td class="field-body">response
## CubeService.update_or_create
update_or_create(`cube: TM1py.Objects.Cube.Cube`, `**kwargs`) → requests.models.Response

**update if exists else create**
## Parameters:
|Parameter|Description|
|---|---|
|`cube`||
## Returns:</th><td class="field-body">
## CubeService.update_storage_dimension_order
update_storage_dimension_order(`cube_name: str, dimension_names: Iterable[str]`) → float

**Update the storage dimension order of a cube**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`||
|`dimension_names`||
## Returns: 
Float: -23.076489699337078 (percent change in memory usage)


## DimensionService
class TM1py.DimensionService(`rest: TM1py.Services.RestService.RestService`)

**Service to handle Object Updates for TM1 Dimensions**
## DimensionService.create
create(`dimension: TM1py.Objects.Dimension.Dimension`, `**kwargs`) → requests.models.Response

**Create a dimension**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension`|instance of TM1py.Dimension|
## Returns:</th><td class="field-body">response
## DimensionService.create_element_attributes_through_ti
create_element_attributes_through_ti(`dimension: TM1py.Objects.Dimension.Dimension`, `**kwargs`)

**:param dimension. Instance of TM1py.Objects.Dimension class**
Returns:
 

## DimensionService.delete
delete(`dimension_name: str`, `**kwargs`) → requests.models.Response

**Delete a dimension**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`|Name of the dimension|
## Returns:</th><td class="field-body">
## DimensionService.execute_mdx
execute_mdx(`dimension_name: str`, `mdx: str`, `**kwargs`) → List[T]

**Execute MDX against Dimension. **
Requires }ElementAttributes_ Cube of the dimension to exist !  
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`|Name of the Dimension|
|`mdx`|valid Dimension-MDX Statement|
## Returns: 
List of Element names

## DimensionService.exists
exists(`dimension_name: str`, `**kwargs`) → bool

**Check if dimension exists**
## Returns:</th><td class="field-body">
## DimensionService.get
get(`dimension_name: str`, `**kwargs`) → TM1py.Objects.Dimension.Dimension

**Get a Dimension**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
## Returns:</th><td class="field-body">
## DimensionService.get_all_names
get_all_names(`skip_control_dims: bool = False`, `**kwargs`) → List[str]

**Ask TM1 Server for list of all dimension names**
## Returns:</th><td class="field-body">List of Strings
## DimensionService.get_number_of_dimensions
get_number_of_dimensions(`skip_control_dims: bool = False`, `**kwargs`) → int

**Ask TM1 Server for number of dimensions**
## Returns:</th><td class="field-body">Number of dimensions
## DimensionService.update
update(`dimension: TM1py.Objects.Dimension.Dimension`, `**kwargs`)

**Update an existing dimension**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension`|instance of TM1py.Dimension|
## Returns:</th><td class="field-body">None
## DimensionService.update_or_create
update_or_create(`dimension: TM1py.Objects.Dimension.Dimension`, `**kwargs`)

**update if exists else create**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension`||
## Returns:</th><td class="field-body">

## ElementService
class TM1py.ElementService(`rest: TM1py.Services.RestService.RestService`)

**Service to handle Object Updates for TM1 Dimension (resp. Hierarchy) Elements**
## ElementService.add_edges
add_edges(`dimension_name: str, hierarchy_name: str = None, edges: Dict[Tuple[str, str], int] = None, **kwargs`) → requests.models.Response

**Add Edges to hierarchy. Fails if one edge already exists.**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`edges`||
## Returns: 


## ElementService.add_element_attributes
add_element_attributes(`dimension_name: str, hierarchy_name: str, element_attributes: List[TM1py.Objects.ElementAttribute.ElementAttribute], **kwargs`)

**Add element attributes to hierarchy. Fails if one element attribute already exists.**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`element_attributes`||
## Returns: 


## ElementService.add_elements
add_elements(`dimension_name: str, hierarchy_name: str, elements: List[TM1py.Objects.Element.Element], **kwargs`)

**Add elements to hierarchy. Fails if one element already exists.**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`elements`||
## Returns: 


## ElementService.attribute_cube_exists
attribute_cube_exists(`dimension_name: str`, `**kwargs`) → bool

## ElementService.create
create(`dimension_name: str`, `hierarchy_name: str`, `element: TM1py.Objects.Element.Element`, `**kwargs`) → requests.models.Response

## ElementService.create_element_attribute
create_element_attribute(`dimension_name: str`, `hierarchy_name: str`, `element_attribute: TM1py.Objects.ElementAttribute.ElementAttribute`, `**kwargs`) → requests.models.Response

**like AttrInsert**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`element_attribute`|instance of TM1py.ElementAttribute|
## Returns: 


## ElementService.delete
delete(`dimension_name: str`, `hierarchy_name: str`, `element_name: str`, `**kwargs`) → requests.models.Response

## ElementService.delete_element_attribute
delete_element_attribute(`dimension_name: str`, `hierarchy_name: str`, `element_attribute: str`, `**kwargs`) → requests.models.Response

**like AttrDelete**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`element_attribute`|instance of TM1py.ElementAttribute|
## Returns: 


## ElementService.element_is_ancestor
element_is_ancestor(`dimension_name: str`, `hierarchy_name: str`, `ancestor_name: str`, `element_name: str`, `method: str = None`) → bool

**Element is Ancestor**
<p>:Note, unlike the related function in TM1 (<cite>ELISANC</cite> or <cite>ElementIsAncestor</cite>), this function will return False
if an invalid element is passed; but will raise an exception if an invalid dimension, or hierarchy is passed  
<p>For <cite>method</cite> you can pass 3 three values
value <cite>TI</cite> performs best, but requires admin permissions
Value ‘TM1DrillDownMember’ performs well when element is a leaf.
Value ‘Descendants’ performs well when <cite>ancestor_name</cite> and <cite>element_name</cite> are Consolidations.  
<p>If no value is passed, function defaults to ‘TI’ for user with admin permissions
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
:param mdx: valid dimension mdx statement
:param top_records: number of records to return, default: all elements no limit
:param member_properties: list of member properties (e.g., Name, UniqueName, Type, Weight, Attributes/Color)
to return, will always return the Name property
:param parent_properties: list of parent properties (e.g., Name, UniqueName, Type, Weight, Attributes/Color)  
<blockquote>
<div>to return, can be None or empty</blockquote>
## Parameters:
|Parameter|Description|
|---|---|
|`element_properties`|list of element properties (e.g., Name, UniqueName, Type, Level, Index,|
<p>Attributes/Color) to return, can be empty
Returns:
dictionary of members, unique names, weights, types, and parents  

## ElementService.exists
exists(`dimension_name: str`, `hierarchy_name: str`, `element_name: str`, `**kwargs`) → bool

## ElementService.get
get(`dimension_name: str`, `hierarchy_name: str`, `element_name: str`, `**kwargs`) → TM1py.Objects.Element.Element

## ElementService.get_alias_element_attributes
get_alias_element_attributes(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → List[str]

<dd>## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
## Returns: 


## ElementService.get_all_element_identifiers
get_all_element_identifiers(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveSet

**Get all element names and alias values in a hierarchy**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
## Returns: 


## ElementService.get_all_leaf_element_identifiers
get_all_leaf_element_identifiers(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveSet

**Get all element names and alias values for leaf elements in a hierarchy**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
## Returns: 


## ElementService.get_attribute_of_elements
get_attribute_of_elements(`dimension_name: str`, `hierarchy_name: str`, `attribute: str`, `elements: Union[str`, `List[str]] = None`, `exclude_empty_cells: bool = True`, `element_unique_names: bool = False`) → dict

<dd><blockquote>
<div>Get element name and attribute value for a set of elements in a hierarchy</blockquote>
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`attribute`|Name of the Attribute|
|`elements`|MDX (Set) expression or iterable of elements|
|`exclude_empty_cells`|Boolean|
|`element_unique_names`|Boolean|
## Returns: 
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
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
## Returns: 


## ElementService.get_element_attributes
get_element_attributes(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → List[TM1py.Objects.ElementAttribute.ElementAttribute]

**Get element attributes from hierarchy**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
## Returns: 


## ElementService.get_element_identifiers
get_element_identifiers(`dimension_name: str, hierarchy_name: str, elements: Union[str, List[str]], **kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveSet

**Get all element names and alias values for a set of elements in a hierarchy**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`elements`|MDX (Set) expression or iterable of elements|
## Returns: 


## ElementService.get_element_names
get_element_names(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → List[str]

**Get all element names**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
## Returns: 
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
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`|Name of the dimension|
|`hierarchy_name`|Name of the hierarchy|
|`level`|Level to filter|
## Returns: 
List of element names

## ElementService.get_elements_filtered_by_attribute
get_elements_filtered_by_attribute(`dimension_name: str, hierarchy_name: str, attribute_name: str, attribute_value: Union[str, float], **kwargs`) → List[str]

**Get all elements from a hierarchy with given attribute value**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`attribute_name`||
|`attribute_value`||
## Returns: 
List of element names

## ElementService.get_elements_filtered_by_wildcard
get_elements_filtered_by_wildcard(`dimension_name: str`, `hierarchy_name: str`, `wildcard: str`, `level: int = None`, `**kwargs`) → List[str]

**Get all element names filtered by wildcard (CaseAndSpaceInsensitive) and level in a hierarchy**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`|Name of the dimension|
|`hierarchy_name`|Name of the hierarchy|
|`wildcard`|wildcard to filter|
|`level`|Level to filter|
## Returns: 
List of element names

## ElementService.get_leaf_element_names
get_leaf_element_names(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → List[str]

## ElementService.get_leaf_elements
get_leaf_elements(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → List[TM1py.Objects.Element.Element]

## ElementService.get_leaves_under_consolidation
get_leaves_under_consolidation(`dimension_name: str`, `hierarchy_name: str`, `consolidation: str`, `max_depth: int = None`, `**kwargs`) → List[str]

**Get all leaves under a consolidated element**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`|name of dimension|
|`hierarchy_name`|name of hierarchy|
|`consolidation`|name of consolidated Element|
|`max_depth`|99 if not passed|
## Returns: 


## ElementService.get_level_names
get_level_names(`dimension_name: str`, `hierarchy_name: str`, `descending: bool = True`, `**kwargs`) → List[str]

## ElementService.get_levels_count
get_levels_count(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → int

## ElementService.get_members_under_consolidation
get_members_under_consolidation(`dimension_name: str`, `hierarchy_name: str`, `consolidation: str`, `max_depth: int = None`, `leaves_only: bool = False`, `**kwargs`) → List[str]

**Get all members under a consolidated element**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`|name of dimension|
|`hierarchy_name`|name of hierarchy|
|`consolidation`|name of consolidated Element|
|`max_depth`|99 if not passed|
|`leaves_only`|Only Leaf Elements or all Elements|
## Returns: 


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
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`parent`||
|`component`||
## Returns: 


## ElementService.update
update(`dimension_name: str`, `hierarchy_name: str`, `element: TM1py.Objects.Element.Element`, `**kwargs`) → requests.models.Response


## GitService
class TM1py.GitService(`rest: TM1py.Services.RestService.RestService`)

**Service to interact with GIT**
## GitService.COMMON_PARAMETERS
COMMON_PARAMETERS = {'author': 'Author', 'branch': 'Branch', 'config': 'Config', 'email': 'Email', 'force': 'Force', 'message': 'Message', 'new_branch': 'NewBranch', 'passphrase': 'Passphrase', 'password': 'Password', 'private_key': 'PrivateKey', 'public_key': 'PublicKey', 'username': 'Username'}`

## GitService.git_execute_plan
git_execute_plan(`plan_id: str`, `**kwargs`) → requests.models.Response

**Executes a plan based on the planid**
:param plan_id: GitPlan id  

## GitService.git_get_plans
git_get_plans(`**kwargs`) → List[TM1py.Objects.GitPlan.GitPlan]

**Gets a list of currently available GIT plans**

## GitService.git_init
git_init(`git_url: str`, `deployment: str`, `username: str = None`, `password: str = None`, `public_key: str = None`, `private_key: str = None`, `passphrase: str = None`, `force: bool = None`, `config: dict = None`, `**kwargs`) → TM1py.Objects.Git.Git

**Initialize GIT service, returns Git object**
:param git_url: file or http(s) path to GIT repository
:param deployment: name of selected deployment group
:param username: GIT username
:param password: GIT password
:param public_key: SSH public key, available from PAA V2.0.9.4
:param private_key: SSH private key, available from PAA V2.0.9.4
:param passphrase: Passphrase for decrypting private key, if set
:param force: reset git context on True
:param config: Dictionary containing git configuration parameters  

## GitService.git_pull
git_pull(`branch: str`, `force: bool = None`, `execute: bool = None`, `username: str = None`, `password: str = None`, `public_key: str = None`, `private_key: str = None`, `passphrase: str = None`, `**kwargs`) → requests.models.Response

**Creates a gitpull plan, returns response**
:param branch: The name of source branch
:param force: A flag passed in for evaluating preconditions
:param execute: Executes the plan right away if True
:param username: GIT username
:param password: GIT password
:param public_key: SSH public key, available from PAA V2.0.9.4
:param private_key: SSH private key, available from PAA V2.0.9.4
:param passphrase: Passphrase for decrypting private key, if set  

## GitService.git_push
git_push(`message: str`, `author: str`, `email: str`, `branch: str = None`, `new_branch: str = None`, `force: bool = False`, `username: str = None`, `password: str = None`, `public_key: str = None`, `private_key: str = None`, `passphrase: str = None`, `execute: bool = None`, `**kwargs`) → requests.models.Response

**Creates a gitpush plan, returns response**
:param message: Commit message
:param author: Name of commit author
:param email: Email of commit author
:param branch: The branch which last commit will be used as parent commit for new branch.
Must be empty if GIT repo is empty
:param new_branch: If specified, creates a new branch and pushes the commit onto it. If not specified,
pushes to the branch specified in “Branch”
:param force: A flag passed in for evaluating preconditions
:param username: GIT username
:param password: GIT password
:param public_key: SSH public key, available from PAA V2.0.9.4
:param private_key: SSH private key, available from PAA V2.0.9.4
:param passphrase: Passphrase for decrypting private key, if set
:param execute: Executes the plan right away if True  

## GitService.git_status
git_status(`username: str = None`, `password: str = None`, `public_key: str = None`, `private_key: str = None`, `passphrase: str = None`, `**kwargs`) → TM1py.Objects.Git.Git

**Get GIT status, returns Git object**
:param username: GIT username
:param password: GIT password
:param public_key: SSH public key, available from PAA V2.0.9.4
:param private_key: SSH private key, available from PAA V2.0.9.4
:param passphrase: Passphrase for decrypting private key, if set  

## GitService.git_uninit
git_uninit(`force: bool = False`, `**kwargs`)

**Unitialize GIT service**
## Parameters:
|Parameter|Description|
|---|---|
|`force`|clean up git context when True|

## GitService.tm1project_delete
tm1project_delete()

## GitService.tm1project_get
tm1project_get() → TM1py.Objects.GitProject.TM1Project

**_summary_**

## GitService.tm1project_put
tm1project_put(`tm1_project: TM1py.Objects.GitProject.TM1Project`) → requests.models.Response


## HierarchyService
class TM1py.HierarchyService(`rest: TM1py.Services.RestService.RestService`)

**Service to handle Object Updates for TM1 Hierarchies**
## HierarchyService.EDGES_WORKAROUND_VERSIONS
EDGES_WORKAROUND_VERSIONS = ('11.0.002', '11.0.003', '11.1.000')`

## HierarchyService.add_edges
add_edges(`dimension_name: str, hierarchy_name: str = None, edges: Dict[Tuple[str, str], int] = None, **kwargs`) → requests.models.Response

**Add Edges to hierarchy. Fails if one edge already exists.**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`edges`||
## Returns: 


## HierarchyService.add_element_attributes
add_element_attributes(`dimension_name: str, hierarchy_name: str, element_attributes: List[TM1py.Objects.ElementAttribute.ElementAttribute], **kwargs`)

**Add element attributes to hierarchy. Fails if one element attribute already exists.**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`element_attributes`||
## Returns: 


## HierarchyService.add_elements
add_elements(`dimension_name: str, hierarchy_name: str, elements: List[TM1py.Objects.Element.Element], **kwargs`)

**Add elements to hierarchy. Fails if one element already exists.**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`elements`||
## Returns: 


## HierarchyService.create
create(`hierarchy: TM1py.Objects.Hierarchy.Hierarchy`, `**kwargs`)

**Create a hierarchy in an existing dimension**
## Parameters:
|Parameter|Description|
|---|---|
|`hierarchy`||
## Returns:</th><td class="field-body">
## HierarchyService.delete
delete(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → requests.models.Response

## HierarchyService.exists
exists(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → bool

<dd>## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
## Returns: 


## HierarchyService.get
get(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → TM1py.Objects.Hierarchy.Hierarchy

**get hierarchy**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`|name of the dimension|
|`hierarchy_name`|name of the hierarchy|
## Returns: 


## HierarchyService.get_all_names
get_all_names(`dimension_name: str`, `**kwargs`) → List[str]

**get all names of existing Hierarchies in a dimension**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
## Returns:</th><td class="field-body">
## HierarchyService.get_default_member
get_default_member(`dimension_name: str`, `hierarchy_name: str = None`, `**kwargs`) → Optional[str]

**Get the defined default_member for a Hierarchy.**
Will return the element with index 1, if default member is not specified explicitly in }HierarchyProperty Cube  
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
## Returns: 
String, name of Member

## HierarchyService.get_hierarchy_summary
get_hierarchy_summary(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → Dict[str, int]

## HierarchyService.is_balanced
is_balanced(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`)

**Check if hierarchy is balanced**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
## Returns: 


## HierarchyService.remove_all_edges
remove_all_edges(`dimension_name: str`, `hierarchy_name: str = None`, `**kwargs`) → requests.models.Response

## HierarchyService.remove_edges_under_consolidation
remove_edges_under_consolidation(`dimension_name: str`, `hierarchy_name: str`, `consolidation_element: str`, `**kwargs`) → List[requests.models.Response]

<dd>## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`|Name of the dimension|
|`hierarchy_name`|Name of the hierarchy|
|`consolidation_element`|Name of the Consolidated element|
## Returns: 
response

## HierarchyService.update
update(`hierarchy: TM1py.Objects.Hierarchy.Hierarchy`, `**kwargs`) → List[requests.models.Response]

**update a hierarchy. It’s a two step process: **
1. Update Hierarchy
2. Update Element-Attributes  
<p>Function caters for Bug with Edge Creation:
<a class="reference external" href="https://www.ibm.com/developerworks/community/forums/html/topic?id=75f2b99e-6961-4c71-9364-1d5e1e083eff">https://www.ibm.com/developerworks/community/forums/html/topic?id=75f2b99e-6961-4c71-9364-1d5e1e083eff</a>  
## Parameters:
|Parameter|Description|
|---|---|
|`hierarchy`|instance of TM1py.Hierarchy|
## Returns:</th><td class="field-body">list of responses
## HierarchyService.update_default_member
update_default_member(`dimension_name: str`, `hierarchy_name: str = None`, `member_name: str = ''`, `**kwargs`) → requests.models.Response

**Update the default member of a hierarchy.**
Currently implemented through TI, since TM1 API does not supports default member updates yet.  
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`member_name`||
## Returns: 


## HierarchyService.update_element_attributes
update_element_attributes(`hierarchy: TM1py.Objects.Hierarchy.Hierarchy`, `**kwargs`)

**Update the elementattributes of a hierarchy**
## Parameters:
|Parameter|Description|
|---|---|
|`hierarchy`|Instance of TM1py.Hierarchy|
## Returns:</th><td class="field-body">
## HierarchyService.update_or_create
update_or_create(`hierarchy: TM1py.Objects.Hierarchy.Hierarchy`, `**kwargs`)

**update if exists else create**
## Parameters:
|Parameter|Description|
|---|---|
|`Hierarchy`||
## Returns:</th><td class="field-body">

## MonitoringService
class TM1py.MonitoringService(`rest: TM1py.Services.RestService.RestService`)

**Service to Query and Cancel Threads in TM1**
## MonitoringService.cancel_all_running_threads
cancel_all_running_threads(`**kwargs`) → list

## MonitoringService.cancel_thread
cancel_thread(`thread_id: int`, `**kwargs`) → requests.models.Response

**Kill a running thread**
## Parameters:
|Parameter|Description|
|---|---|
|`thread_id`||
## Returns:</th><td class="field-body">
## MonitoringService.close_all_sessions
close_all_sessions(`**kwargs`) → list

## MonitoringService.close_session
close_session(`session_id`, `**kwargs`) → requests.models.Response

## MonitoringService.disconnect_all_users
disconnect_all_users(`**kwargs`) → list

## MonitoringService.disconnect_user
disconnect_user(`user_name: str`, `**kwargs`) → requests.models.Response

**Disconnect User**
## Parameters:
|Parameter|Description|
|---|---|
|`user_name`||
## Returns:</th><td class="field-body">
## MonitoringService.get_active_session_threads
get_active_session_threads(`exclude_idle: bool = True`, `**kwargs`)

## MonitoringService.get_active_threads
get_active_threads(`**kwargs`)

**Return a list of non-idle threads from the TM1 Server**
## Returns:</th><td class="field-body">list: TM1 threads as dict
## MonitoringService.get_active_users
get_active_users(`**kwargs`) → List[TM1py.Objects.User.User]

**Get the activate users in TM1**
## Returns:</th><td class="field-body">List of TM1py.User instances
## MonitoringService.get_current_user
get_current_user(`**kwargs`)

## MonitoringService.get_sessions
get_sessions(`include_user: bool = True`, `include_threads: bool = True`, `**kwargs`) → List[T]

## MonitoringService.get_threads
get_threads(`**kwargs`) → List[T]

**Return a dict of the currently running threads from the TM1 Server**
## Returns:</th><td class="field-body">dict: the response
## MonitoringService.user_is_active
user_is_active(`user_name: str`, `**kwargs`) → bool

**Check if user is currently active in TM1**
## Parameters:
|Parameter|Description|
|---|---|
|`user_name`||
## Returns:</th><td class="field-body">Boolean

## PowerBiService
class TM1py.PowerBiService(`tm1_rest`)

<dd>## PowerBiService.execute_mdx
execute_mdx(`mdx`, `**kwargs`) → pandas.core.frame.DataFrame

## PowerBiService.execute_view
execute_view(`cube_name`, `view_name`, `private`, `**kwargs`) → pandas.core.frame.DataFrame

## PowerBiService.get_member_properties
get_member_properties(`dimension_name: str`, `hierarchy_name: str`, `member_selection: collections.abc.Iterable = None`, `skip_consolidations: bool = True`, `attributes: collections.abc.Iterable = None`, `skip_parents: bool = False`, `level_names=None`, `parent_attribute: str = None`) → pandas.core.frame.DataFrame

<dd>## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`|Name of the dimension|
|`hierarchy_name`|Name of the hierarchy in the dimension|
|`member_selection`|Selection of members. Iterable or valid MDX string|
|`skip_consolidations`|Boolean flag to skip consolidations|
|`attributes`|Selection of attributes. Iterable. If None retrieve all.|
|`level_names`|List of labels for parent columns. If None use level names from TM1.|
|`skip_parents`|Boolean Flag to skip parent columns.|
|`parent_attribute`|Attribute to be displayed in parent columns. If None, parent name is used.|
## Returns: 
pandas DataFrame


## ProcessService
class TM1py.ProcessService(`rest: TM1py.Services.RestService.RestService`)

**Service to handle Object Updates for TI Processes**
## ProcessService.compile
compile(`name: str`, `**kwargs`) → List[T]

**Compile a Process. Return List of Syntax errors.**
## Parameters:
|Parameter|Description|
|---|---|
|`name`||
## Returns:</th><td class="field-body">
## ProcessService.compile_process
compile_process(`process: TM1py.Objects.Process.Process`, `**kwargs`) → List[T]

**Compile a Process. Return List of Syntax errors.**
## Parameters:
|Parameter|Description|
|---|---|
|`process`||
## Returns:</th><td class="field-body">
## ProcessService.create
create(`process: TM1py.Objects.Process.Process`, `**kwargs`) → requests.models.Response

**Create a new process on TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`process`|Instance of TM1py.Process class|
## Returns:</th><td class="field-body">Response
## ProcessService.debug_add_breakpoint
debug_add_breakpoint(`debug_id: str`, `break_point: TM1py.Objects.ProcessDebugBreakpoint.ProcessDebugBreakpoint`, `**kwargs`) → requests.models.Response

## ProcessService.debug_continue
debug_continue(`debug_id: str`, `**kwargs`) → Dict[KT, VT]

## ProcessService.debug_get_breakpoints
debug_get_breakpoints(`debug_id: str`, `**kwargs`) → List[T]

## ProcessService.debug_get_variable_values
debug_get_variable_values(`debug_id: str`, `**kwargs`) → Dict[KT, VT]

## ProcessService.debug_process
debug_process(`process_name: str`, `timeout: float = None`, `**kwargs`) → Dict[KT, VT]

## ProcessService.debug_remove_breakpoint
debug_remove_breakpoint(`debug_id: str`, `breakpoint_id: int`, `**kwargs`) → requests.models.Response

## ProcessService.debug_step_out
debug_step_out(`debug_id: str`, `**kwargs`) → Dict[KT, VT]

**Resumes execution and runs until next breakpoint or current process has finished.**

## ProcessService.debug_step_over
debug_step_over(`debug_id: str`, `**kwargs`) → Dict[KT, VT]

## ProcessService.debug_update_breakpoint
debug_update_breakpoint(`debug_id: str`, `break_point: TM1py.Objects.ProcessDebugBreakpoint.ProcessDebugBreakpoint`, `**kwargs`) → requests.models.Response

## ProcessService.delete
delete(`name: str`, `**kwargs`) → requests.models.Response

**Delete a process in TM1**
## Parameters:
|Parameter|Description|
|---|---|
|`name`||
## Returns:</th><td class="field-body">Response
## ProcessService.evaluate_boolean_ti_expression
evaluate_boolean_ti_expression(`formula: str`)

## ProcessService.evaluate_ti_expression
evaluate_ti_expression(`formula: str`, `**kwargs`) → str

<dd><dl class="docutils">
<dt>This function is same functionality as hitting “Evaluate” within variable formula editor in TI</dt>
<dd>Function creates temporary TI and then starts a debug session on that TI
EnableTIDebugging=T must be present in .cfg file
Only suited for Deb and one-off uses, don’t incorporate into dataframe lambda function</dd>
</dl>
## Parameters:
|Parameter|Description|
|---|---|
|`formula`|a valid tm1 variable formula (no double quotes, no equals sign, semicolon optional)
## Returns:</th><td class="field-body">string result from formula
## ProcessService.execute
execute(`process_name: str`, `parameters: Dict[KT`, `VT] = None`, `timeout: float = None`, `cancel_at_timeout: bool = False`, `**kwargs`) → requests.models.Response

**Ask TM1 Server to execute a process. Call with parameter names as keyword arguments:**
tm1.processes.execute(“Bedrock.Server.Wait”, pLegalEntity=”UK01”)  
## Parameters:
|Parameter|Description|
|---|---|
|`process_name`||
|`parameters`|Deprecated! dictionary, e.g. {“Parameters”: [ { “Name”: “pLegalEntity”, “Value”: “UK01” }] }|
|`timeout`|Number of seconds that the client will wait to receive the first byte.|
|`cancel_at_timeout`|Abort operation in TM1 when timeout is reached|
## Returns: 


## ProcessService.execute_process_with_return
execute_process_with_return(`process: TM1py.Objects.Process.Process`, `timeout: float = None`, `cancel_at_timeout: bool = False`, `**kwargs`) → Tuple[bool, str, str]

**Run unbound TI code directly.**
## Parameters:
|Parameter|Description|
|---|---|
|`process`|a TI Process Object|
|`timeout`|Number of seconds that the client will wait to receive the first byte.|
|`cancel_at_timeout`|Abort operation in TM1 when timeout is reached|
|`kwargs`|dictionary of process parameters and values|
## Returns: 
success (boolean), status (String), error_log_file (String)

## ProcessService.execute_ti_code
execute_ti_code(`lines_prolog: Iterable[str], lines_epilog: Iterable[str] = None, **kwargs`) → requests.models.Response

**Execute lines of code on the TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`lines_prolog`|list - where each element is a valid statement of TI code.|
|`lines_epilog`|list - where each element is a valid statement of TI code.|

## ProcessService.execute_with_return
execute_with_return(`process_name: str`, `timeout: float = None`, `cancel_at_timeout: bool = False`, `**kwargs`) → Tuple[bool, str, str]

**Ask TM1 Server to execute a process.**
pass process parameters as keyword arguments to this function. E.g:  
<dl class="docutils">
<dt>self.tm1.processes.execute_with_return(</dt>
<dd>process_name=”Bedrock.Server.Wait”,
pWaitSec=2)</dd>
</dl>
## Parameters:
|Parameter|Description|
|---|---|
|`process_name`|name of the TI process|
|`timeout`|Number of seconds that the client will wait to receive the first byte.|
|`cancel_at_timeout`|Abort operation in TM1 when timeout is reached|
|`kwargs`|dictionary of process parameters and values|
## Returns: 
success (boolean), status (String), error_log_file (String)

## ProcessService.exists
exists(`name: str`, `**kwargs`) → bool

**Check if Process exists.**
## Parameters:
|Parameter|Description|
|---|---|
|`name`||
## Returns:</th><td class="field-body">
## ProcessService.get
get(`name_process: str`, `**kwargs`) → TM1py.Objects.Process.Process

**Get a process from TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`name_process`||
## Returns:</th><td class="field-body">Instance of the TM1py.Process
## ProcessService.get_all
get_all(`skip_control_processes: bool = False`, `**kwargs`) → List[TM1py.Objects.Process.Process]

**Get a processes from TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`skip_control_processes`|bool, True to exclude processes that begin with “}” or “{”|
## Returns:</th><td class="field-body">List, instances of the TM1py.Process
## ProcessService.get_all_names
get_all_names(`skip_control_processes: bool = False`, `**kwargs`) → List[str]

**Get List with all process names from TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`skip_control_processes`|bool, True to exclude processes that begin with “}” or “{”|
## Returns:</th><td class="field-body">List of Strings
## ProcessService.get_error_log_file_content
get_error_log_file_content(`file_name: str`, `**kwargs`) → str

**Get content of error log file (e.g. TM1ProcessError_20180926213819_65708356_979b248b-232e622c6.log)**
## Parameters:
|Parameter|Description|
|---|---|
|`file_name`|name of the error log file in the TM1 log directory|
## Returns:</th><td class="field-body">String, content of the file
## ProcessService.get_last_message_from_processerrorlog
get_last_message_from_processerrorlog(`process_name: str`, `**kwargs`) → str

**Get the latest ProcessErrorLog from a process entity**
## Parameters:
|Parameter|Description|
|---|---|
|`process_name`|name of the process|
## Returns:</th><td class="field-body">String - the errorlog, e.g.:  “Error: Data procedure line (9): Invalid key:<p>Dimension Name: “Product”, Element Name (Key): “ProductA””  

## ProcessService.get_processerrorlogs
get_processerrorlogs(`process_name: str`, `**kwargs`) → List[T]

**Get all ProcessErrorLog entries for a process**
## Parameters:
|Parameter|Description|
|---|---|
|`process_name`|name of the process|
## Returns:</th><td class="field-body">list - Collection of ProcessErrorLogs
## ProcessService.search_string_in_code
search_string_in_code(`search_string: str`, `skip_control_processes: bool = False`, `**kwargs`) → List[str]

**Ask TM1 Server for list of process names that contain string anywhere in code tabs: Prolog,Metadata,Data,Epilog**
will not search DataSource, Parameters, Variables, or Attributes  
## Parameters:
|Parameter|Description|
|---|---|
|`search_string`|case insensitive string to search for|
|`skip_control_processes`|bool, True to exclude processes that begin with “}” or “{”|
## Returns: 
List of strings

## ProcessService.search_string_in_name
search_string_in_name(`name_startswith: str = None`, `name_contains: Iterable[T_co] = None`, `name_contains_operator: str = 'and'`, `skip_control_processes: bool = False`, `**kwargs`) → List[str]

**Ask TM1 Server for list of process names that contain or start with string**
## Parameters:
|Parameter|Description|
|---|---|
|`name_startswith`|str, process name begins with (case insensitive)|
|`name_contains`|iterable, found anywhere in name (case insensitive)|
|`name_contains_operator`|‘and’ or ‘or’|
|`skip_control_processes`|bool, True to exclude processes that begin with “}” or “{”|

## ProcessService.update
update(`process: TM1py.Objects.Process.Process`, `**kwargs`) → requests.models.Response

**Update an existing Process on TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`process`|Instance of TM1py.Process class|
## Returns:</th><td class="field-body">Response
## ProcessService.update_or_create
update_or_create(`process: TM1py.Objects.Process.Process`, `**kwargs`) → requests.models.Response

**Update or Create a Process on TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`process`|Instance of TM1py.Process class|
## Returns:</th><td class="field-body">Response

## RestService
class TM1py.RestService(`**kwargs`)

**Low level communication with TM1 instance through HTTP.**
Allows to execute HTTP Methods  
<blockquote>
<div><ul class="simple">
<li>GET|
<li>POST|
<li>PATCH|
<li>DELETE|
</blockquote>
<dl class="docutils">
<dt>Takes Care of</dt>
<dd><ul class="first last simple">
<li>Encodings|
<li>TM1 User-Login|
<li>HTTP Headers|
<li>HTTP Session Management|
<li>Response Handling|
</dd>
</dl>
<p>Based on requests module  
## RestService.DELETE
DELETE(`url: str, data: Union[str, bytes], headers: Dict[KT, VT] = None, timeout: float = None, **kwargs`)

**Delete request against TM1 instance**
:param url:  String, for instance : /api/v1/Dimensions(‘plan_business_unit’)
:param data: the payload
:param headers: custom headers
:param timeout: Number of seconds that the client will wait to receive the first byte.
Returns:
response object  

## RestService.GET
GET(`url: str`, `data: Union[str`, `bytes] = ''`, `headers: Dict[KT`, `VT] = None`, `timeout: float = None`, `**kwargs`)

**Perform a GET request against TM1 instance**
:param url:
:param data: the payload
:param headers: custom headers
:param timeout: Number of seconds that the client will wait to receive the first byte.
Returns:
response object  

## RestService.HEADERS
HEADERS = {'Accept': 'application/json;odata.metadata=none,text/plain', 'Connection': 'keep-alive', 'Content-Type': 'application/json; odata.streaming=true; charset=utf-8', 'TM1-SessionContext': 'TM1py', 'User-Agent': 'TM1py'}`

## RestService.PATCH
PATCH(`url: str, data: Union[str, bytes], headers: Dict[KT, VT] = None, timeout: float = None, **kwargs`)

**PATCH request against the TM1 instance**
:param url: String, for instance : /api/v1/Dimensions(‘plan_business_unit’)
:param data: the payload
:param headers: custom headers
:param timeout: Number of seconds that the client will wait to receive the first byte.
Returns:
response object  

## RestService.POST
POST(`url: str, data: Union[str, bytes], headers: Dict[KT, VT] = None, timeout: float = None, **kwargs`)

**POST request against the TM1 instance**
:param url:
:param data: the payload
:param headers: custom headers
:param timeout: Number of seconds that the client will wait to receive the first byte.
Returns:
response object  

## RestService.PUT
PUT(`url: str, data: Union[str, bytes], headers: Dict[KT, VT] = None, timeout: float = None, **kwargs`)

**PUT request against the TM1 instance**
:param url: String, for instance : /api/v1/Dimensions(‘plan_business_unit’)
:param data: the payload
:param headers: custom headers
:param timeout: Number of seconds that the client will wait to receive the first byte.
Returns:
response object  

## RestService.add_compact_json_header
add_compact_json_header() → str

## RestService.add_http_header
add_http_header(`key: str`, `value: str`)

<dl class="staticmethod">
## RestService.b64_decode_password
static `b64_decode_password(`encrypted_password: str`) → str

**b64 decoding**
:param encrypted_password: encrypted password with b64
Returns:
password in plain text  

<dl class="staticmethod">
## RestService.build_response_from_raw_bytes
static `build_response_from_raw_bytes(`data: bytes`) → requests.models.Response

## RestService.cancel_async_operation
cancel_async_operation(`async_id: str`, `**kwargs`)

## RestService.cancel_running_operation
cancel_running_operation()

<dl class="staticmethod">
## RestService.disable_http_warnings
static `disable_http_warnings()

## RestService.get_http_header
get_http_header(`key: str`) → str

## RestService.get_monitoring_service
get_monitoring_service()

## RestService.is_admin
is_admin

## RestService.is_connected
is_connected() → bool

**Check if Connection to TM1 Server is established.**
## Returns:  
<blockquote>
<div>Boolean</blockquote>

## RestService.logout
logout(`timeout: float = None`, `**kwargs`)

**End TM1 Session and HTTP session**

## RestService.remove_http_header
remove_http_header(`key: str`)

## RestService.retrieve_async_response
retrieve_async_response(`async_id: str`, `**kwargs`) → requests.models.Response

## RestService.sandboxing_disabled
sandboxing_disabled

## RestService.session_id
session_id

## RestService.set_version
set_version()

<dl class="staticmethod">
## RestService.translate_to_boolean
static `translate_to_boolean(`value`) → bool

**Takes a boolean or string (eg. true, True, FALSE, etc.) value and returns (boolean) True or False**
:param value: True, ‘true’, ‘false’ or ‘False’ …
Returns:
 

<dl class="staticmethod">
## RestService.urllib3_response_from_bytes
static `urllib3_response_from_bytes(`data: bytes`) → http.client.HTTPResponse

<dl class="staticmethod">
## RestService.verify_response
static `verify_response(`response: requests.models.Response`)

**check if Status Code is OK**
## Parameters
<blockquote>
<div><dl class="docutils">
<dt><cite>response</cite>: String</dt>
<dd>the response that is returned from a method call</dd>
</dl>
</blockquote>
## Exceptions:</th><td class="field-body">TM1pyException, raises TM1pyException when Code is not 200, 204 etc.
## RestService.version
version

<dl class="staticmethod">
## RestService.wait_time_generator
static `wait_time_generator(`timeout: int`)


## SandboxService
class TM1py.SandboxService(`rest: TM1py.Services.RestService.RestService`)

**Service to handle sandboxes in TM1**
## SandboxService.create
create(`sandbox: TM1py.Objects.Sandbox.Sandbox`, `**kwargs`) → requests.models.Response

**create a new sandbox in TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`sandbox`|Sandbox|
## Returns:</th><td class="field-body">response
## SandboxService.delete
delete(`sandbox_name: str`, `**kwargs`) → requests.models.Response

**delete a sandbox in TM1**
## Parameters:
|Parameter|Description|
|---|---|
|`sandbox_name`||
## Returns:</th><td class="field-body">response
## SandboxService.exists
exists(`sandbox_name: str`, `**kwargs`) → bool

**check if the sandbox exists in TM1**
## Parameters:
|Parameter|Description|
|---|---|
|`sandbox_name`|String|
## Returns:</th><td class="field-body">bool
## SandboxService.get
get(`sandbox_name: str`, `**kwargs`) → TM1py.Objects.Sandbox.Sandbox

**get a sandbox from TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`sandbox_name`|str|
## Returns:</th><td class="field-body">instance of TM1py.Sandbox
## SandboxService.get_all
get_all(`**kwargs`) → List[TM1py.Objects.Sandbox.Sandbox]

**get all sandboxes from TM1 Server**
## Returns:</th><td class="field-body">List of TM1py.Sandbox instances
## SandboxService.get_all_names
get_all_names(`**kwargs`) → List[str]

**get all sandbox names**
## Parameters:
|Parameter|Description|
|---|---|
|`kwargs`||
## Returns:</th><td class="field-body">
## SandboxService.merge
merge(`source_sandbox_name: str`, `target_sandbox_name: str`, `clean_after: bool = False`, `**kwargs`) → requests.models.Response

**merge one sandbox into another**
## Parameters:
|Parameter|Description|
|---|---|
|`source_sandbox_name`|str|
|`target_sandbox_name`|str|
|`clean_after`|bool: Reset source sandbox after merging|
## Returns: 
response

## SandboxService.publish
publish(`sandbox_name: str`, `**kwargs`) → requests.models.Response

**publish existing sandbox to base**
## Parameters:
|Parameter|Description|
|---|---|
|`sandbox_name`|str|
## Returns:</th><td class="field-body">response
## SandboxService.reset
reset(`sandbox_name: str`, `**kwargs`) → requests.models.Response

**reset all changes in specified sandbox**
## Parameters:
|Parameter|Description|
|---|---|
|`sandbox_name`|str|
## Returns:</th><td class="field-body">response
## SandboxService.update
update(`sandbox: TM1py.Objects.Sandbox.Sandbox`, `**kwargs`) → requests.models.Response

**update a sandbox in TM1**
## Parameters:
|Parameter|Description|
|---|---|
|`sandbox`||
## Returns:</th><td class="field-body">response

## SecurityService
class TM1py.SecurityService(`rest: TM1py.Services.RestService.RestService`)

**Service to handle Security stuff**
## SecurityService.add_user_to_groups
add_user_to_groups(`user_name: str, groups: Iterable[str], **kwargs`) → requests.models.Response

<dd>## Parameters:
|Parameter|Description|
|---|---|
|`user_name`|name of user|
|`groups`|iterable of groups|
## Returns: 
response

## SecurityService.create_group
create_group(`group_name: str`, `**kwargs`) → requests.models.Response

**Create a Security group in the TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`group_name`||
## Returns:</th><td class="field-body">
## SecurityService.create_user
create_user(`user: TM1py.Objects.User.User`, `**kwargs`) → requests.models.Response

**Create a user on TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`user`|instance of TM1py.User|
## Returns:</th><td class="field-body">response
## SecurityService.delete_group
delete_group(`group_name: str`, `**kwargs`) → requests.models.Response

**Delete a group in the TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`group_name`||
## Returns:</th><td class="field-body">
## SecurityService.delete_user
delete_user(`user_name: str`, `**kwargs`) → requests.models.Response

**Delete user on TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`user_name`||
## Returns:</th><td class="field-body">response
## SecurityService.determine_actual_group_name
determine_actual_group_name(`group_name: str`, `**kwargs`) → str

## SecurityService.determine_actual_user_name
determine_actual_user_name(`user_name: str`, `**kwargs`) → str

## SecurityService.get_all_groups
get_all_groups(`**kwargs`) → List[str]

**Get all groups from TM1 Server**
## Returns:</th><td class="field-body">List of strings
## SecurityService.get_all_user_names
get_all_user_names(`**kwargs`)

**Get all user names from TM1 Server**
## Returns:</th><td class="field-body">List of TM1py.User instances
## SecurityService.get_all_users
get_all_users(`**kwargs`)

**Get all users from TM1 Server**
## Returns:</th><td class="field-body">List of TM1py.User instances
## SecurityService.get_current_user
get_current_user(`**kwargs`) → TM1py.Objects.User.User

**Get user and group assignments of this session**
## Returns:</th><td class="field-body">instance of TM1py.User
## SecurityService.get_custom_security_groups
get_custom_security_groups(`**kwargs`) → List[str]

## SecurityService.get_groups
get_groups(`user_name: str`, `**kwargs`) → List[str]

**Get the groups of a user in TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`user_name`||
## Returns:</th><td class="field-body">List of strings
## SecurityService.get_read_only_users
get_read_only_users(`**kwargs`) → List[str]

## SecurityService.get_user
get_user(`user_name: str`, `**kwargs`) → TM1py.Objects.User.User

**Get user from TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`user_name`||
## Returns:</th><td class="field-body">instance of TM1py.User
## SecurityService.get_user_names_from_group
get_user_names_from_group(`group_name: str`, `**kwargs`) → List[str]

**Get all users from group**
## Parameters:
|Parameter|Description|
|---|---|
|`group_name`||
## Returns:</th><td class="field-body">List of strings
## SecurityService.get_users_from_group
get_users_from_group(`group_name: str`, `**kwargs`)

**Get all users from group**
## Parameters:
|Parameter|Description|
|---|---|
|`group_name`||
## Returns:</th><td class="field-body">List of TM1py.User instances
## SecurityService.group_exists
group_exists(`group_name: str`, `**kwargs`) → bool

## SecurityService.remove_user_from_group
remove_user_from_group(`group_name: str`, `user_name: str`, `**kwargs`) → requests.models.Response

**Remove user from group in TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`group_name`||
|`user_name`||
## Returns: 
response

## SecurityService.security_refresh
security_refresh(`**kwargs`) → requests.models.Response

## SecurityService.update_user
update_user(`user: TM1py.Objects.User.User`, `**kwargs`) → requests.models.Response

**Update user on TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`user`|instance of TM1py.User|
## Returns:</th><td class="field-body">response
## SecurityService.update_user_password
update_user_password(`user_name: str`, `password: str`, `**kwargs`) → requests.models.Response

## SecurityService.user_exists
user_exists(`user_name: str`, `**kwargs`) → bool


## ServerService
class TM1py.ServerService(`rest: TM1py.Services.RestService.RestService`)

**Service to query common information from the TM1 Server**
## ServerService.activate_audit_log
activate_audit_log()

## ServerService.deactivate_audit_log
deactivate_audit_log()

## ServerService.execute_audit_log_delta_request
execute_audit_log_delta_request(`**kwargs`) → Dict[KT, VT]

## ServerService.execute_message_log_delta_request
execute_message_log_delta_request(`**kwargs`) → Dict[KT, VT]

## ServerService.execute_transaction_log_delta_request
execute_transaction_log_delta_request(`**kwargs`) → Dict[KT, VT]

## ServerService.get_active_configuration
get_active_configuration(`**kwargs`) → Dict[KT, VT]

**Read effective(!) TM1 config settings as dictionary from TM1 Server**
## Returns:</th><td class="field-body">config as dictionary
## ServerService.get_admin_host
get_admin_host(`**kwargs`) → str

## ServerService.get_audit_log_entries
get_audit_log_entries(`user: str = None`, `object_type: str = None`, `object_name: str = None`, `since: datetime.datetime = None`, `until: datetime.datetime = None`, `top: int = None`, `**kwargs`) → Dict[KT, VT]

<dd>## Parameters:
|Parameter|Description|
|---|---|
|`user`|UserName|
|`object_type`|ObjectType|
|`object_name`|ObjectName|
|`since`|of type datetime. If it doesn’t have tz information, UTC is assumed.|
|`until`|of type datetime. If it doesn’t have tz information, UTC is assumed.|
|`top`|int|
## Returns: 


## ServerService.get_configuration
get_configuration(`**kwargs`) → Dict[KT, VT]

## ServerService.get_data_directory
get_data_directory(`**kwargs`) → str

## ServerService.get_last_process_message_from_messagelog
get_last_process_message_from_messagelog(`process_name: str`, `**kwargs`) → Optional[str]

**Get the latest message log entry for a process**
## Parameters:
|Parameter|Description|
|---|---|
|`process_name`|name of the process|
## Returns:</th><td class="field-body">String - the message, for instance: “Ausführung normal beendet, verstrichene Zeit 0.03  Sekunden”
## ServerService.get_message_log_entries
get_message_log_entries(`reverse: bool = True`, `since: datetime.datetime = None`, `until: datetime.datetime = None`, `top: int = None`, `logger: str = None`, `level: str = None`, `msg_contains: collections.abc.Iterable = None`, `msg_contains_operator: str = 'and'`, `**kwargs`) → Dict[KT, VT]

<dd>## Parameters:
|Parameter|Description|
|---|---|
|`reverse`|Boolean|
|`since`|of type datetime. If it doesn’t have tz information, UTC is assumed.|
|`until`|of type datetime. If it doesn’t have tz information, UTC is assumed.|
|`top`|Integer|
|`logger`|string, eg TM1.Server, TM1.Chore, TM1.Mdx.Interface, TM1.Process|
|`level`|string, ERROR, WARNING, INFO, DEBUG, UNKNOWN|
|`msg_contains`|iterable, find substring in log message; list of substrings will be queried as AND statement|
|`msg_contains_operator`|‘and’ or ‘or’|
|`kwargs`||
## Returns: 
Dict of server log

## ServerService.get_product_version
get_product_version(`**kwargs`) → str

**Ask TM1 Server for its version**
## Returns:</th><td class="field-body">String, the version
## ServerService.get_server_name
get_server_name(`**kwargs`) → str

**Ask TM1 Server for its name**
## Returns:</th><td class="field-body">String, the server name
## ServerService.get_static_configuration
get_static_configuration(`**kwargs`) → Dict[KT, VT]

**Read TM1 config settings as dictionary from TM1 Server**
## Returns:</th><td class="field-body">config as dictionary
## ServerService.get_transaction_log_entries
get_transaction_log_entries(`reverse: bool = True`, `user: str = None`, `cube: str = None`, `since: datetime.datetime = None`, `until: datetime.datetime = None`, `top: int = None`, `**kwargs`) → Dict[KT, VT]

<dd>## Parameters:
|Parameter|Description|
|---|---|
|`reverse`|Boolean|
|`user`|UserName|
|`cube`|CubeName|
|`since`|of type datetime. If it doesn’t have tz information, UTC is assumed.|
|`until`|of type datetime. If it doesn’t have tz information, UTC is assumed.|
|`top`|int|
## Returns: 


## ServerService.initialize_audit_log_delta_requests
initialize_audit_log_delta_requests(`filter=None`, `**kwargs`)

## ServerService.initialize_message_log_delta_requests
initialize_message_log_delta_requests(`filter=None`, `**kwargs`)

## ServerService.initialize_transaction_log_delta_requests
initialize_transaction_log_delta_requests(`filter=None`, `**kwargs`)

## ServerService.save_data
save_data(`**kwargs`) → requests.models.Response

## ServerService.start_performance_monitor
start_performance_monitor()

## ServerService.stop_performance_monitor
stop_performance_monitor()

## ServerService.update_static_configuration
update_static_configuration(`configuration: Dict[KT, VT]`) → requests.models.Response

**Update the .cfg file and triggers TM1 to re-read the file.**
## Parameters:
|Parameter|Description|
|---|---|
|`configuration`||
## Returns:</th><td class="field-body">Response
<dl class="staticmethod">
## ServerService.utc_localize_time
static `utc_localize_time(`timestamp`)

## ServerService.write_to_message_log
write_to_message_log(`level: str`, `message: str`, `**kwargs`) → None

<dd>## Parameters:
|Parameter|Description|
|---|---|
|`level`|string, FATAL, ERROR, WARN, INFO, DEBUG|
|`message`|string|
## Returns: 



## SubsetService
class TM1py.SubsetService(`rest: TM1py.Services.RestService.RestService`)

**Service to handle Object Updates for TM1 Subsets (dynamic and static)**
## SubsetService.create
create(`subset: TM1py.Objects.Subset.Subset`, `private: bool = False`, `**kwargs`) → requests.models.Response

**create subset on the TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`subset`|TM1py.Subset, the subset that shall be created|
|`private`|boolean|
## Returns: 
string: the response

## SubsetService.delete
delete(`subset_name: str`, `dimension_name: str`, `hierarchy_name: str = None`, `private: bool = False`, `**kwargs`) → requests.models.Response

**Delete an existing subset on the TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`subset_name`|String, name of the subset|
|`dimension_name`|String, name of the dimension|
|`hierarchy_name`|String, name of the hierarchy|
|`private`|Boolean|
## Returns: 


## SubsetService.delete_elements_from_static_subset
delete_elements_from_static_subset(`dimension_name: str`, `hierarchy_name: str`, `subset_name: str`, `private: bool`, `**kwargs`) → requests.models.Response

## SubsetService.exists
exists(`subset_name: str`, `dimension_name: str`, `hierarchy_name: str = None`, `private: bool = False`, `**kwargs`) → bool

**checks if private or public subset exists**
## Parameters:
|Parameter|Description|
|---|---|
|`subset_name`||
|`dimension_name`||
|`hierarchy_name`||
|`private`||
## Returns: 
boolean

## SubsetService.get
get(`subset_name: str`, `dimension_name: str`, `hierarchy_name: str = None`, `private: bool = False`, `**kwargs`) → TM1py.Objects.Subset.Subset

**get a subset from the TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`subset_name`|string, name of the subset|
|`dimension_name`|string, name of the dimension|
|`hierarchy_name`|string, name of the hierarchy|
|`private`|Boolean|
## Returns: 
instance of TM1py.Subset

## SubsetService.get_all_names
get_all_names(`dimension_name: str`, `hierarchy_name: str = None`, `private: bool = False`, `**kwargs`) → List[str]

**get names of all private or public subsets in a hierarchy**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`private`|Boolean|
## Returns: 
List of Strings

## SubsetService.get_element_names
get_element_names(`dimension_name: str`, `hierarchy_name: str`, `subset_name: str`, `private: bool = False`, `**kwargs`)

**Get elements from existing (dynamic or static) subset**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`subset_name`||
|`private`||
|`kwargs`||
## Returns: 


## SubsetService.make_static
make_static(`subset_name: str`, `dimension_name: str`, `hierarchy_name: str = None`, `private: bool = False`) → requests.models.Response

**convert a dynamic subset into static subset on the TM1 Server**
:param subset_name: String, name of the subset
:param dimension_name: String, name of the dimension
:param hierarchy_name: String, name of the hierarchy
:param private: Boolean
Returns:
response  

## SubsetService.update
update(`subset: TM1py.Objects.Subset.Subset`, `private: bool = False`, `**kwargs`) → requests.models.Response

**update a subset on the TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`subset`|instance of TM1py.Subset.|
|`private`|Boolean|
## Returns: 
response

## SubsetService.update_or_create
update_or_create(`subset: TM1py.Objects.Subset.Subset`, `private: bool = False`, `**kwargs`) → requests.models.Response

**update if exists else create**
## Parameters:
|Parameter|Description|
|---|---|
|`subset`||
|`private`||
## Returns: 



## TM1Service
class TM1py.TM1Service(`**kwargs`)

**All features of TM1py are exposed through this service**
<p>Can be saved and restored from File, to avoid multiple authentication with TM1.  
## TM1Service.connection
connection

## TM1Service.logout
logout(`**kwargs`)

## TM1Service.re_authenticate
re_authenticate()

## TM1Service.restore_from_file
restore_from_file(`file_name`)

## TM1Service.save_to_file
save_to_file(`file_name`)

## TM1Service.version
version

## TM1Service.whoami
whoami


## ViewService
class TM1py.ViewService(`rest: TM1py.Services.RestService.RestService`)

**Service to handle Object Updates for cube views (NativeViews and MDXViews)**
## ViewService.create
create(`view: Union[TM1py.Objects.MDXView.MDXView, TM1py.Objects.NativeView.NativeView], private: bool = False, **kwargs`) → requests.models.Response

**create a new view on TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`view`|instance of subclass of TM1py.View (TM1py.NativeView or TM1py.MDXView)|
|`private`|boolean|
## Returns: 
Response

## ViewService.delete
delete(`cube_name: str`, `view_name: str`, `private: bool = False`, `**kwargs`) → requests.models.Response

**Delete an existing view (MDXView or NativeView) on the TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`|String, name of the cube|
|`view_name`|String, name of the view|
|`private`|Boolean|
## Returns: 
String, the response

## ViewService.exists
exists(`cube_name: str`, `view_name: str`, `private: bool = None`, `**kwargs`)

**Checks if view exists as private, public or both**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`|string, name of the cube|
|`view_name`|string, name of the view|
|`private`|boolean, if None: check for private and public|
<p>:return boolean tuple  

## ViewService.get
get(`cube_name: str`, `view_name: str`, `private: bool = False`, `**kwargs`) → TM1py.Objects.View.View

## ViewService.get_all
get_all(`cube_name: str`, `include_elements: bool = True`, `**kwargs`) → Tuple[List[TM1py.Objects.View.View], List[TM1py.Objects.View.View]]

**Get all public and private views from cube.**
:param cube_name: String, name of the cube.
:param include_elements: false to return view details without elements, faster
Returns:
2 Lists of TM1py.View instances: private views, public views  

## ViewService.get_all_names
get_all_names(`cube_name: str`, `**kwargs`) → Tuple[List[str], List[str]]

<dd>## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`||
## Returns:</th><td class="field-body">
## ViewService.get_mdx_view
get_mdx_view(`cube_name: str`, `view_name: str`, `private: bool = False`, `**kwargs`) → TM1py.Objects.MDXView.MDXView

**Get an MDXView from TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`|String, name of the cube|
|`view_name`|String, name of the MDX view|
|`private`|boolean|
## Returns: 
instance of TM1py.MDXView

## ViewService.get_native_view
get_native_view(`cube_name: str`, `view_name: str`, `private=False`, `**kwargs`) → TM1py.Objects.NativeView.NativeView

**Get a NativeView from TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`|string, name of the cube|
|`view_name`|string, name of the native view|
|`private`|boolean|
## Returns: 
instance of TM1py.NativeView

## ViewService.search_subset_in_native_views
search_subset_in_native_views(`dimension_name: str = None`, `subset_name: str = None`, `cube_name: str = None`, `include_elements: bool = False`, `**kwargs`) → Tuple[List[TM1py.Objects.View.View], List[TM1py.Objects.View.View]]

**Get all public and private native views that utilize specified dimension subset**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`|string, valid dimension name with subset to query|
|`subset_name`|string, valid subset name to search for in views|
|`cube_name`|str, optionally specify cube to search, otherwise will search all cubes|
|`include_elements`|false to return view details without elements, faster|
## Returns: 
2 Lists of TM1py.View instances: private views, public views

## ViewService.update
update(`view: Union[TM1py.Objects.MDXView.MDXView, TM1py.Objects.NativeView.NativeView], private: bool = False, **kwargs`) → requests.models.Response

**Update an existing view**
## Parameters:
|Parameter|Description|
|---|---|
|`view`|instance of TM1py.NativeView or TM1py.MDXView|
|`private`|boolean|
## Returns: 
response

## ViewService.update_or_create
update_or_create(`view: Union[TM1py.Objects.MDXView.MDXView, TM1py.Objects.NativeView.NativeView], private: bool = False, **kwargs`) → requests.models.Response

**update if exists, else create**
## Parameters:
|Parameter|Description|
|---|---|
|`view`||
|`private`||
|`kwargs`||
## Returns: 




<div class="section" id="tm1-objects">
## TM1 Objects
## Annotation
class TM1py.Annotation(`comment_value: str, object_name: str, dimensional_context: Iterable[str], comment_type: str = 'ANNOTATION', annotation_id: str = None, text: str = '', creator: str = None, created: str = None, last_updated_by: str = None, last_updated: str = None`)

**Abtraction of TM1 Annotation**
## Notes:
<li>Class complete, functional and tested.|
<li>doesn’t cover Attachments though|
## Annotation.body
body

## Annotation.body_as_dict
body_as_dict

## Annotation.comment_value
comment_value

## Annotation.construct_body_for_post
construct_body_for_post(`cube_dimensions`) → Dict[KT, VT]

## Annotation.created
created

## Annotation.dimensional_context
dimensional_context

## Annotation.from_json
from_json(`annotation_as_json: str`) → TM1py.Objects.Annotation.Annotation

**Alternative constructor**
## Parameters:
|Parameter|Description|
|---|---|
|`annotation_as_json`|String, JSON|
## Returns:</th><td class="field-body">instance of TM1py.Process
## Annotation.id
id

## Annotation.last_updated
last_updated

## Annotation.last_updated_by
last_updated_by

## Annotation.move
move(`dimension_order: Iterable[str], dimension: str, target_element: str, source_element: str = None`)

**Move annotation on given dimension from source_element to target_element**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_order`|List, order of the dimensions in the cube|
|`dimension`|dimension name|
|`target_element`|target element name|
|`source_element`|source element name|
## Returns: 


## Annotation.object_name
object_name

## Annotation.text
text


## Application
class TM1py.Application(`path: str, name: str, application_type: Union[TM1py.Objects.Application.ApplicationTypes, str]`)

<dd>## Application.application_id
application_id

## Application.body
body

## Application.body_as_dict
body_as_dict


## Chore
class TM1py.Chore(`name: str, start_time: TM1py.Objects.ChoreStartTime.ChoreStartTime, dst_sensitivity: bool, active: bool, execution_mode: str, frequency: TM1py.Objects.ChoreFrequency.ChoreFrequency, tasks: Iterable[TM1py.Objects.ChoreTask.ChoreTask]`)

**Abstraction of TM1 Chore**
## Chore.MULTIPLE_COMMIT
MULTIPLE_COMMIT = 'MultipleCommit'`

## Chore.SINGLE_COMMIT
SINGLE_COMMIT = 'SingleCommit'`

## Chore.activate
activate()

## Chore.active
active

## Chore.add_task
add_task(`task: TM1py.Objects.ChoreTask.ChoreTask`)

## Chore.body
body

## Chore.body_as_dict
body_as_dict

## Chore.construct_body
construct_body() → str

**construct self.body (json) from the class attributes**
Returns:
String, TM1 JSON representation of a chore  

## Chore.deactivate
deactivate()

## Chore.dst_sensitivity
dst_sensitivity

## Chore.execution_mode
execution_mode

## Chore.frequency
frequency

## Chore.from_dict
from_dict(`chore_as_dict: Dict[KT, VT]`) → TM1py.Objects.Chore.Chore

**Alternative constructor**
## Parameters:
|Parameter|Description|
|---|---|
|`chore_as_dict`|Chore as dict|
## Returns:</th><td class="field-body">Chore, an instance of this class
## Chore.from_json
from_json(`chore_as_json: str`) → TM1py.Objects.Chore.Chore

**Alternative constructor**
## Parameters:
|Parameter|Description|
|---|---|
|`chore_as_json`|string, JSON. Response of /api/v1/Chores(‘x’)/Tasks?$expand=*|
## Returns:</th><td class="field-body">Chore, an instance of this class
## Chore.name
name

## Chore.reschedule
reschedule(`days: int = 0`, `hours: int = 0`, `minutes: int = 0`, `seconds: int = 0`)

## Chore.start_time
start_time

## Chore.tasks
tasks


## ChoreFrequency
class TM1py.ChoreFrequency(`days: Union[str, int], hours: Union[str, int], minutes: Union[str, int], seconds: Union[str, int]`)

**Utility class to handle time representation fore Chore Frequency**
## ChoreFrequency.days
days

## ChoreFrequency.frequency_string
frequency_string

## ChoreFrequency.from_string
from_string(`frequency_string: str`) → TM1py.Objects.ChoreFrequency.ChoreFrequency

## ChoreFrequency.hours
hours

## ChoreFrequency.minutes
minutes

## ChoreFrequency.seconds
seconds


## ChoreStartTime
class TM1py.ChoreStartTime(`year: int`, `month: int`, `day: int`, `hour: int`, `minute: int`, `second: int`, `tz: str = None`)

**Utility class to handle time representation for Chore Start Time**
## ChoreStartTime.add
add(`days: int = 0`, `hours: int = 0`, `minutes: int = 0`, `seconds: int = 0`)

## ChoreStartTime.datetime
datetime

## ChoreStartTime.from_string
from_string(`start_time_string: str`) → TM1py.Objects.ChoreStartTime.ChoreStartTime

## ChoreStartTime.set_time
set_time(`year: int = None`, `month: int = None`, `day: int = None`, `hour: int = None`, `minute: int = None`, `second: int = None`)

## ChoreStartTime.start_time_string
start_time_string

## ChoreStartTime.subtract
subtract(`days: int = 0`, `hours: int = 0`, `minutes: int = 0`, `seconds: int = 0`)


## ChoreTask
class TM1py.ChoreTask(`step: int, process_name: str, parameters: List[Dict[str, str]]`)

**Abstraction of a Chore Task**
<p>A Chore task always conistst of
- The step integer ID: it’s order in the execution plan.  
<blockquote>
<div>1 to n, where n is the last Process in the Chore</blockquote>
<ul class="simple">
<li>The name of the process to execute|
<li>The parameters for the process|
## ChoreTask.body
body

## ChoreTask.body_as_dict
body_as_dict

## ChoreTask.from_dict
from_dict(`chore_task_as_dict: Dict[KT, VT]`)

## ChoreTask.parameters
parameters

## ChoreTask.process_name
process_name

## ChoreTask.step
step


## Cube
class TM1py.Cube(`name: str, dimensions: Iterable[str], rules: Union[str, TM1py.Objects.Rules.Rules, None] = None`)

**Abstraction of a TM1 Cube**
## Cube.body
body

## Cube.dimensions
dimensions

## Cube.feedstrings
feedstrings

## Cube.from_dict
from_dict(`cube_as_dict: Dict[KT, VT]`) → TM1py.Objects.Cube.Cube

**Alternative constructor**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_as_dict`|user as dict|
## Returns:</th><td class="field-body">user, an instance of this class
## Cube.from_json
from_json(`cube_as_json: str`) → TM1py.Objects.Cube.Cube

**Alternative constructor**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_as_json`|user as JSON string|
## Returns:</th><td class="field-body">cube, an instance of this class
## Cube.has_rules
has_rules

## Cube.name
name

## Cube.rules
rules

## Cube.skipcheck
skipcheck

## Cube.undefvals
undefvals


## Dimension
class TM1py.Dimension(`name: str`, `hierarchies: Optional[Iterable[TM1py.Objects.Hierarchy.Hierarchy]] = None`)

**Abstraction of TM1 Dimension**
<p>A Dimension is a container for hierarchies.  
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


## Element
class TM1py.Element(`name, element_type: Union[TM1py.Objects.Element.Element.Types, str], attributes: List[str] = None, unique_name: str = None, index: int = None`)

**Abstraction of TM1 Element**
## Element.ELEMENT_ATTRIBUTES_PREFIX
ELEMENT_ATTRIBUTES_PREFIX = '}ElementAttributes_'`

## Element.Types
class Types

**An enumeration.**
## Element.Types.CONSOLIDATED
CONSOLIDATED = 3`

## Element.Types.NUMERIC
NUMERIC = 1`

## Element.Types.STRING
STRING = 2`


## Element.body
body

## Element.body_as_dict
body_as_dict

## Element.element_attributes
element_attributes

## Element.element_type
element_type

<dl class="staticmethod">
## Element.from_dict
static `from_dict(`element_as_dict: Dict[KT, VT]`) → TM1py.Objects.Element.Element

## Element.index
index

## Element.name
name

## Element.unique_name
unique_name


## ElementAttribute
class TM1py.ElementAttribute(`name: str, attribute_type: Union[TM1py.Objects.ElementAttribute.ElementAttribute.Types, str]`)

**Abstraction of TM1 Element Attributes**
## ElementAttribute.Types
class Types

**An enumeration.**
## ElementAttribute.Types.ALIAS
ALIAS = 3`

## ElementAttribute.Types.NUMERIC
NUMERIC = 1`

## ElementAttribute.Types.STRING
STRING = 2`


## ElementAttribute.attribute_type
attribute_type

## ElementAttribute.body
body

## ElementAttribute.body_as_dict
body_as_dict

## ElementAttribute.from_dict
from_dict(`element_attribute_as_dict: Dict[KT, VT]`) → TM1py.Objects.ElementAttribute.ElementAttribute

## ElementAttribute.from_json
from_json(`element_attribute_as_json: str`) → TM1py.Objects.ElementAttribute.ElementAttribute

## ElementAttribute.name
name


## Git
class TM1py.Git(`url: str`, `deployment: str`, `force: bool`, `deployed_commit: TM1py.Objects.GitCommit.GitCommit`, `remote: TM1py.Objects.GitRemote.GitRemote`, `config: dict = None`)

**Abstraction of Git object**
## Git.config
config

## Git.deployed_commit
deployed_commit

## Git.deployment
deployment

## Git.force
force

## Git.from_dict
from_dict(`json_response: Dict[KT, VT]`) → TM1py.Objects.Git.Git

## Git.remote
remote

## Git.url
url


## GitCommit
class TM1py.GitCommit(`commit_id: str`, `summary: str`, `author: str`)

**Abstraction of Git Commit**
## GitCommit.author
author

## GitCommit.commit_id
commit_id

## GitCommit.summary
summary


## GitPlan
class TM1py.GitPlan(`plan_id: str`, `branch: str`, `force: bool`)

**Base GitPlan abstraction**
## GitPlan.branch
branch

## GitPlan.force
force

## GitPlan.plan_id
plan_id


## GitRemote
class TM1py.GitRemote(`connected: bool, branches: List[str], tags: List[str]`)

**Abstraction of GitRemote**
## GitRemote.branches
branches

## GitRemote.connected
connected

## GitRemote.tags
tags


## Hierarchy
class TM1py.Hierarchy(`name: str`, `dimension_name: str`, `elements: Optional[Iterable[Element]] = None`, `element_attributes: Optional[Iterable[ElementAttribute]] = None`, `edges: Optional[Dict] = None`, `subsets: Optional[Iterable[str]] = None`, `structure: Optional[int] = None`, `default_member: Optional[str] = None`)

**Abstraction of TM1 Hierarchy**
Requires reference to a Dimension  
<p>Elements modeled as a Dictionary where key is the element name and value an instance of TM1py.Element
{  
<blockquote>
<div>‘US’: instance of TM1py.Element,
‘CN’: instance of TM1py.Element,
‘AU’: instance of TM1py.Element</blockquote>
<p>}  
<p>ElementAttributes of type TM1py.Objects.ElementAttribute  
<p>Edges are represented as a TM1py.Utils.CaseAndSpaceInsensitiveTupleDict: 
{  
<blockquote>
<div>(parent1, component1) : 10,
(parent1, component2) : 30</blockquote>
<p>}  
<p>Subsets is list of type TM1py.Subset  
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


## MDXView
class TM1py.MDXView(`cube_name: str`, `view_name: str`, `MDX: str`)

**Abstraction on TM1 MDX view**
<p>IMPORTANT. MDXViews can’t be seen through the old TM1 clients (Archict, Perspectives). They do exist though!  
## MDXView.MDX
MDX

## MDXView.body
body

## MDXView.construct_body
construct_body() → str

## MDXView.from_dict
from_dict(`view_as_dict: Dict[KT, VT], cube_name: str = None`) → TM1py.Objects.MDXView.MDXView

## MDXView.from_json
from_json(`view_as_json: str`, `cube_name: Optional[str] = None`) → TM1py.Objects.MDXView.MDXView

## MDXView.mdx
mdx

## MDXView.substitute_title
substitute_title(`dimension: str`, `hierarchy: str`, `element: str`)

**dimension and hierarchy name are space sensitive!**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension`||
|`hierarchy`||
|`element`||
## Returns: 



## NativeView
class TM1py.NativeView(`cube_name: str`, `view_name: str`, `suppress_empty_columns: Optional[bool] = False`, `suppress_empty_rows: Optional[bool] = False`, `format_string: Optional[str] = '0.#########'`, `titles: Optional[Iterable[TM1py.Objects.Axis.ViewTitleSelection]] = None`, `columns: Optional[Iterable[TM1py.Objects.Axis.ViewAxisSelection]] = None`, `rows: Optional[Iterable[TM1py.Objects.Axis.ViewAxisSelection]] = None`)

**Abstraction of TM1 NativeView (classic cube view)**
## Notes:</th><td class="field-body">Complete, functional and tested## NativeView.MDX
MDX

## NativeView.add_column
add_column(`dimension_name: str`, `subset: Union[TM1py.Objects.Subset.Subset`, `TM1py.Objects.Subset.AnonymousSubset] = None`)

**Add Dimension or Subset to the column-axis**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`|name of the dimension|
|`subset`|instance of TM1py.Subset. Can be None|
## Returns: 


## NativeView.add_row
add_row(`dimension_name: str`, `subset: TM1py.Objects.Subset.Subset = None`)

**Add Dimension or Subset to the row-axis**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`subset`|instance of TM1py.Subset. Can be None instead.|
## Returns: 


## NativeView.add_title
add_title(`dimension_name: str`, `selection: str`, `subset: Union[TM1py.Objects.Subset.Subset`, `TM1py.Objects.Subset.AnonymousSubset] = None`)

**Add subset and element to the titles-axis**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`|name of the dimension.|
|`selection`|name of an element.|
|`subset`|instance of TM1py.Subset. Can be None instead.|
## Returns: 


## NativeView.as_MDX
as_MDX

**Build a valid MDX Query from an Existing cubeview. **
Takes Zero suppression into account. 
Throws an Exception when no elements are place on the columns.
Subsets are referenced in the result-MDX through the TM1SubsetToSet Function  
## Returns:</th><td class="field-body">String, the MDX Query
## NativeView.body
body

## NativeView.columns
columns

## NativeView.format_string
format_string

## NativeView.from_dict
from_dict(`view_as_dict: Dict[KT, VT], cube_name: str = None`) → TM1py.Objects.NativeView.NativeView

## NativeView.from_json
from_json(`view_as_json: str`, `cube_name: Optional[str] = None`) → TM1py.Objects.NativeView.NativeView

**Alternative constructor**
## Parameters:
<div><cite>view_as_json</cite> : string, JSON</blockquote>
## Returns:</th><td class="field-body"><cite>View</cite> : an instance of this class
## NativeView.mdx
mdx

## NativeView.remove_column
remove_column(`dimension_name: str`)

**remove dimension from the column axis**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
## Returns:</th><td class="field-body">
## NativeView.remove_row
remove_row(`dimension_name: str`)

**remove dimension from the row axis**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
## Returns:</th><td class="field-body">
## NativeView.remove_title
remove_title(`dimension_name: str`)

**Remove dimension from the titles-axis**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`|name of the dimension.|
## Returns:</th><td class="field-body">
## NativeView.rows
rows

## NativeView.substitute_title
substitute_title(`dimension: str`, `element: str`)

## NativeView.suppress_empty_cells
suppress_empty_cells

## NativeView.suppress_empty_columns
suppress_empty_columns

## NativeView.suppress_empty_rows
suppress_empty_rows

## NativeView.titles
titles


## Process
class TM1py.Process(`name: str`, `has_security_access: Optional[bool] = False`, `ui_data: str = 'CubeAction=1511x0cDataAction=1503x0cCubeLogChanges=0x0c'`, `parameters: Iterable[T_co] = None`, `variables: Iterable[T_co] = None`, `variables_ui_data: Iterable[T_co] = None`, `prolog_procedure: str = ''`, `metadata_procedure: str = ''`, `data_procedure: str = ''`, `epilog_procedure: str = ''`, `datasource_type: str = 'None'`, `datasource_ascii_decimal_separator: str = '.'`, `datasource_ascii_delimiter_char: str = ';'`, `datasource_ascii_delimiter_type: str = 'Character'`, `datasource_ascii_header_records: int = 1`, `datasource_ascii_quote_character: str = ''`, `datasource_ascii_thousand_separator: str = '`, `'`, `datasource_data_source_name_for_client: str = ''`, `datasource_data_source_name_for_server: str = ''`, `datasource_password: str = ''`, `datasource_user_name: str = ''`, `datasource_query: str = ''`, `datasource_uses_unicode: bool = True`, `datasource_view: str = ''`, `datasource_subset: str = ''`)

**Abstraction of a TM1 Process.**
<p>IMPORTANT. doesn’t work with Processes that were generated through the Wizard  
## Process.AUTO_GENERATED_STATEMENTS
AUTO_GENERATED_STATEMENTS = '#****Begin: Generated Statements***\r\n#****End: Generated Statements****\r\n'`

## Process.BEGIN_GENERATED_STATEMENTS
BEGIN_GENERATED_STATEMENTS = '#****Begin: Generated Statements***'`

## Process.END_GENERATED_STATEMENTS
END_GENERATED_STATEMENTS = '#****End: Generated Statements****'`

## Process.MAX_STATEMENTS
MAX_STATEMENTS = 16380`

<dl class="staticmethod">
## Process.add_generated_string_to_code
static `add_generated_string_to_code(`code: str`) → str

## Process.add_parameter
add_parameter(`name: str, prompt: str, value: Union[str, int, float], parameter_type: Optional[str] = None`)

<dd>## Parameters:
|Parameter|Description|
|---|---|
|`name`||
|`prompt`||
|`value`||
|`parameter_type`|introduced in TM1 11 REST API, therefor optional. if Not given type is derived from value|
## Returns: 


## Process.add_variable
add_variable(`name: str`, `variable_type: str`)

**add variable to the process**
## Parameters:
|Parameter|Description|
|---|---|
|`name`|<ul>
<li>|
|
|`variable_type`|‘String’ or ‘Numeric’|
## Returns: 


## Process.body
body

## Process.data_procedure
data_procedure

## Process.datasource_ascii_decimal_separator
datasource_ascii_decimal_separator

## Process.datasource_ascii_delimiter_char
datasource_ascii_delimiter_char

## Process.datasource_ascii_delimiter_type
datasource_ascii_delimiter_type

## Process.datasource_ascii_header_records
datasource_ascii_header_records

## Process.datasource_ascii_quote_character
datasource_ascii_quote_character

## Process.datasource_ascii_thousand_separator
datasource_ascii_thousand_separator

## Process.datasource_data_source_name_for_client
datasource_data_source_name_for_client

## Process.datasource_data_source_name_for_server
datasource_data_source_name_for_server

## Process.datasource_password
datasource_password

## Process.datasource_query
datasource_query

## Process.datasource_subset
datasource_subset

## Process.datasource_type
datasource_type

## Process.datasource_user_name
datasource_user_name

## Process.datasource_uses_unicode
datasource_uses_unicode

## Process.datasource_view
datasource_view

## Process.drop_parameter_types
drop_parameter_types()

## Process.epilog_procedure
epilog_procedure

## Process.from_dict
from_dict(`process_as_dict: Dict[KT, VT]`) → TM1py.Objects.Process.Process

<dd>## Parameters:
|Parameter|Description|
|---|---|
|`process_as_dict`|Dictionary, process as dictionary|
## Returns:</th><td class="field-body">an instance of this class
## Process.from_json
from_json(`process_as_json: str`) → TM1py.Objects.Process.Process

<dd>## Parameters:
|Parameter|Description|
|---|---|
|`process_as_json`|response of /api/v1/Processes(‘x’)?$expand=*|
## Returns:</th><td class="field-body">an instance of this class
## Process.has_security_access
has_security_access

## Process.metadata_procedure
metadata_procedure

## Process.name
name

## Process.parameters
parameters

## Process.prolog_procedure
prolog_procedure

## Process.remove_parameter
remove_parameter(`name: str`)

## Process.remove_variable
remove_variable(`name: str`)

## Process.variables
variables


## Rules
class TM1py.Rules(`rules: str`)

**Abstraction of Rules on a cube.**
<dl class="docutils">
<dt>rules_analytics</dt>
<dd>A collection of rulestatements, where each statement is stored in uppercase without linebreaks.
comments are not included.</dd>
</dl>
## Rules.KEYWORDS
KEYWORDS = ['SKIPCHECK', 'FEEDSTRINGS', 'UNDEFVALS', 'FEEDERS']`

## Rules.feeder_statements
feeder_statements

## Rules.feedstrings
feedstrings

## Rules.has_feeders
has_feeders

## Rules.init_analytics
init_analytics()

## Rules.rule_statements
rule_statements

## Rules.rules_analytics
rules_analytics

## Rules.skipcheck
skipcheck

## Rules.text
text

## Rules.undefvals
undefvals


## Sandbox
class TM1py.Sandbox(`name: str`, `include_in_sandbox_dimension: bool = True`)

**Abstraction of a TM1 Sandbox**
## Sandbox.body
body

## Sandbox.from_dict
from_dict(`sandbox_as_dict: Dict[KT, VT]`) → TM1py.Objects.Sandbox.Sandbox

**Alternative constructor**
## Parameters:
|Parameter|Description|
|---|---|
|`sandbox_as_dict`|user as dict|
## Returns:</th><td class="field-body">an instance of this class
## Sandbox.from_json
from_json(`sandbox_as_json: str`) → TM1py.Objects.Sandbox.Sandbox

**Alternative constructor**
## Parameters:
|Parameter|Description|
|---|---|
|`sandbox_as_json`|user as JSON string|
## Returns:</th><td class="field-body">sandbox, an instance of this class
## Sandbox.include_in_sandbox_dimension
include_in_sandbox_dimension

## Sandbox.name
name


## Server
class TM1py.Server(`server_as_dict: Dict[KT, VT]`)

**Abstraction of the TM1 Server**
## Notes:</th><td class="field-body">contains the information you get from <a class="reference external" href="http://localhost:5895/api/v1/Servers">http://localhost:5895/api/v1/Servers</a>
no methods so far
## Subset
class TM1py.Subset(`subset_name: str`, `dimension_name: str`, `hierarchy_name: str = None`, `alias: str = None`, `expression: str = None`, `elements: Iterable[str] = None`)

**Abstraction of the TM1 Subset (dynamic and static)**
## Subset.add_elements
add_elements(`elements: Iterable[str]`)

**add Elements to static subsets**
## Parameters:
<div><cite>elements</cite> : list of element names</blockquote>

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
## Parameters:
<div><dl class="docutils">
<dt><cite>subset_as_json</cite> <span class="classifier-delimiter">: <span class="classifier">string, JSON</dt>
<dd>representation of Subset as specified in CSDL</dd>
</dl>
</blockquote>
## Returns:</th><td class="field-body"><cite>Subset</cite> : an instance of this class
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


## User
class TM1py.User(`name: str, groups: Iterable[str], friendly_name: Optional[str] = None, password: Optional[str] = None, user_type: Union[TM1py.Objects.User.UserType, str] = None, enabled: bool = None`)

**Abstraction of a TM1 User**
## User.add_group
add_group(`group_name: str`)

## User.body
body

## User.construct_body
construct_body() → str

**construct body (json) from the class attributes**
Returns:
String, TM1 JSON representation of a user  

## User.enabled
enabled

## User.friendly_name
friendly_name

## User.from_dict
from_dict(`user_as_dict: Dict[KT, VT]`) → TM1py.Objects.User.User

**Alternative constructor**
## Parameters:
|Parameter|Description|
|---|---|
|`user_as_dict`|user as dict|
## Returns:</th><td class="field-body">user, an instance of this class
## User.from_json
from_json(`user_as_json: str`)

**Alternative constructor**
## Parameters:
|Parameter|Description|
|---|---|
|`user_as_json`|user as JSON string|
## Returns:</th><td class="field-body">user, an instance of this class
## User.groups
groups

## User.is_admin
is_admin

## User.name
name

## User.password
password

## User.remove_group
remove_group(`group_name: str`)

## User.user_type
user_type


## View
class TM1py.View(`cube: str`, `name: str`)

**Abstraction of TM1 View**
serves as a parentclass for TM1py.Objects.MDXView and TM1py.Objects.NativeView  
## View.body
body() → str

## View.cube
cube

## View.mdx
mdx

## View.name
name


## ViewAxisSelection
class TM1py.ViewAxisSelection(`dimension_name: str, subset: Union[TM1py.Objects.Subset.Subset, TM1py.Objects.Subset.AnonymousSubset]`)

**Describes what is selected in a dimension on an axis. Can be a Registered Subset or an Anonymous Subset**
## ViewAxisSelection.body
body

## ViewAxisSelection.body_as_dict
body_as_dict

## ViewAxisSelection.dimension_name
dimension_name

## ViewAxisSelection.hierarchy_name
hierarchy_name

## ViewAxisSelection.subset
subset


## ViewTitleSelection
class TM1py.ViewTitleSelection(`dimension_name: str, subset: Union[TM1py.Objects.Subset.AnonymousSubset, TM1py.Objects.Subset.Subset], selected: str`)

**Describes what is selected in a dimension on the view title.**
Can be a Registered Subset or an Anonymous Subset  
## ViewTitleSelection.body
body

## ViewTitleSelection.dimension_name
dimension_name

## ViewTitleSelection.hierarchy_name
hierarchy_name

## ViewTitleSelection.selected
selected

## ViewTitleSelection.subset
subset



## Exceptions
## Exceptions.Exceptions.TM1pyTimeout
class TM1py.Exceptions.Exceptions.TM1pyTimeout(`method: str`, `url: str`, `timeout: float`)

## Exceptions.Exceptions.TM1pyVersionException
class TM1py.Exceptions.Exceptions.TM1pyVersionException(`function: str`, `required_version`)

## Exceptions.Exceptions.TM1pyNotAdminException
class TM1py.Exceptions.Exceptions.TM1pyNotAdminException(`function: str`)

## Exceptions.Exceptions.TM1pyRestException
class TM1py.Exceptions.Exceptions.TM1pyRestException(`response: str, status_code: int, reason: str, headers: Mapping[KT, VT_co]`)

**Exception for failing REST operations**
## Exceptions.Exceptions.TM1pyRestException.headers
headers

## Exceptions.Exceptions.TM1pyRestException.reason
reason

## Exceptions.Exceptions.TM1pyRestException.response
response

## Exceptions.Exceptions.TM1pyRestException.status_code
status_code


## Exceptions.Exceptions.TM1pyException
class TM1py.Exceptions.Exceptions.TM1pyException(`message`)

**The default exception for TM1py**

## Exceptions.Exceptions.TM1pyWriteFailureException
class TM1py.Exceptions.Exceptions.TM1pyWriteFailureException(`statuses: List[str], error_log_files: List[str]`)

## Exceptions.Exceptions.TM1pyWritePartialFailureException
class TM1py.Exceptions.Exceptions.TM1pyWritePartialFailureException(`statuses: List[str], error_log_files: List[str], attempts: int`)


