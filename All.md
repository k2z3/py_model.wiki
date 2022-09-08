## Parameters:
|Parameter|Description|
|---|---|
|`annotation`|instance of TM1py.Annotation|

# Developer Interface

This part of the documentation covers all the classes of TM1py.

## TM1 Services
## AnnotationService
<em class="property">class `<code class="descclassname">TM1py.</code>__AnnotationService__(`rest: TM1py.Services.RestService.RestService`)
**Service to handle Object Updates for TM1 CellAnnotations**
## AnnotationService.create
__create__(`annotation: TM1py.Objects.Annotation.Annotation`, `**kwargs`) → requests.models.Response
**create an Annotation**
## Parameters:
|Parameter|Description|
|---|---|
|`annotation`|instance of TM1py.Annotation|

## AnnotationService.create_many
__create_many__(`annotations: Iterable[TM1py.Objects.Annotation.Annotation], **kwargs`) → requests.models.Response
**create an Annotation**
## Parameters:
|Parameter|Description|
|---|---|
|`annotations`|instances of TM1py.Annotation|

## AnnotationService.delete
__delete__(`annotation_id: str`, `**kwargs`) → requests.models.Response
**delete Annotation**
## Parameters:
|Parameter|Description|
|---|---|
|`annotation_id`|string, the id of the annotation|

## AnnotationService.get
__get__(`annotation_id: str`, `**kwargs`) → TM1py.Objects.Annotation.Annotation
**get an annotation from any cube through its unique id**
## Parameters:
|Parameter|Description|
|---|---|
|`annotation_id`|String, the id of the annotation|

## AnnotationService.get_all
__get_all__(`cube_name: str`, `**kwargs`) → List[TM1py.Objects.Annotation.Annotation]
**get all annotations from given cube as a List.**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`||

## AnnotationService.update
__update__(`annotation: TM1py.Objects.Annotation.Annotation`, `**kwargs`) → requests.models.Response
<dd><p>update Annotation.
updateable attributes: commentValue</p>
## Parameters:
|Parameter|Description|
|---|---|
|`annotation`|instance of TM1py.Annotation|


## ApplicationService
<em class="property">class `<code class="descclassname">TM1py.</code>__ApplicationService__(`tm1_rest: &lt;module 'TM1py.Services.RestService' from '/home/docs/checkouts/readthedocs.org/user_builds/tm1py/checkouts/latest/TM1py/Services/RestService.py'&gt;`)
**Service to Read and Write TM1 Applications**
## ApplicationService.create
__create__(`application: Union[TM1py.Objects.Application.Application, TM1py.Objects.Application.DocumentApplication], private: bool = False, **kwargs`) → requests.models.Response
**Create Planning Analytics application**
## Parameters:
|Parameter|Description|
|---|---|
|`application`|instance of Application|
|`private`|boolean|
## Returns: 


## ApplicationService.create_document_from_file
__create_document_from_file__(`path_to_file: str`, `application_path: str`, `application_name: str`, `private: bool = False`, `**kwargs`) → requests.models.Response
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
__delete__(`path: str, application_type: Union[str, TM1py.Objects.Application.ApplicationTypes], application_name: str, private: bool = False, **kwargs`) → requests.models.Response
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
__exists__(`path: str, application_type: Union[str, TM1py.Objects.Application.ApplicationTypes], name: str, private: bool = False, **kwargs`) → bool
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
__get__(`path: str, application_type: Union[str, TM1py.Objects.Application.ApplicationTypes], name: str, private: bool = False, **kwargs`) → TM1py.Objects.Application.Application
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
__get_document__(`path: str`, `name: str`, `private: bool = False`, `**kwargs`) → TM1py.Objects.Application.DocumentApplication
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
__rename__(`path: str, application_type: Union[str, TM1py.Objects.Application.ApplicationTypes], application_name: str, new_application_name: str, private: bool = False, **kwargs`)
## ApplicationService.update
__update__(`application: Union[TM1py.Objects.Application.Application, TM1py.Objects.Application.DocumentApplication], private: bool = False, **kwargs`) → requests.models.Response
**Update Planning Analytics application**
## Parameters:
|Parameter|Description|
|---|---|
|`application`|instance of Application|
|`private`|boolean|
## Returns: 


## ApplicationService.update_document_from_file
__update_document_from_file__(`path_to_file: str`, `application_path: str`, `application_name: str`, `private: bool = False`, `**kwargs`) → requests.models.Response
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
__update_or_create_document_from_file__(`path: str`, `name: str`, `path_to_file: str`, `private: bool = False`, `**kwargs`) → requests.models.Response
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
<em class="property">class `<code class="descclassname">TM1py.</code>__CellService__(`tm1_rest: TM1py.Services.RestService.RestService`)
**Service to handle Read and Write operations to TM1 cubes**
## CellService.activate_transactionlog
__activate_transactionlog__(`*args`, `**kwargs`) → requests.models.Response
**Activate Transactionlog for one or many cubes**
## Parameters:
|Parameter|Description|
|---|---|
|`args`|one or many cube names|
## Returns:</th><td class="field-body">
## CellService.begin_changeset
__begin_changeset__() → str
**begin a change set**
## Returns:</th><td class="field-body">Change set ID
## CellService.check_cell_feeders
__check_cell_feeders__(`cube_name: str, elements: Union[Iterable[T_co], str], dimensions: Iterable[str] = None, sandbox_name: str = None, **kwargs`) → Dict[KT, VT]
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
:return: fed cell descriptor</p>

## CellService.clear
__clear__(`cube: str`, `**kwargs`)
**Takes the cube name and keyword argument pairs of dimensions and MDX expressions:**
<p><a href="#id1"><span class="problematic" id="id2">``</a>`
tm1.cells.clear(</p>
<blockquote>
<div>cube=”Sales”,
salesregion=”{[Sales Region].[Australia],[Sales Region].[New Zealand]}”,
product=”{[Product].[ABC]}”,
time=”{[Time].[2022].Children}”)</blockquote>
<p><a href="#id3"><span class="problematic" id="id4">``</a><a href="#id5"><span class="problematic" id="id6">`</a></p>
<p>Make sure that the keyword argument names (e.g. product) map with the dimension names (e.g. Product) in the cube.
Spaces in the dimension name (e.g., “Sales Region”) must be omitted in the keyword (e.g. “salesregion”)</p>
## Parameters:
|Parameter|Description|
|---|---|
|`cube`|name of the cube|
|`kwargs`|keyword argument pairs of dimension names and mdx set expressions|
## Returns: 


## CellService.clear_spread
__clear_spread__(`cube: str, unique_element_names: Iterable[str], sandbox_name: str = None, **kwargs`) → requests.models.Response
<dd><p>Execute clear spread
:param cube: name of the cube
:param unique_element_names: target cell coordinates as unique element names (e.g. [“[d1].[c1]”,”[d2].[e3]”])
:param sandbox_name: str
:return:</p>

## CellService.clear_with_mdx
__clear_with_mdx__(`cube: str`, `mdx: str`, `sandbox_name: str = None`, `**kwargs`)
<dd><p>clear a slice in a cube based on an MDX query.
Function requires admin permissions, since TM1py uses an unbound TI with a <cite>ViewZeroOut</cite> statement.</p>
## Parameters:
|Parameter|Description|
|---|---|
|`cube`|name of the cube|
|`mdx`|a valid MDX query|
|`sandbox_name`|a valid existing sandbox for the current user|
|`kwargs`||
## Returns: 


## CellService.create_cellset
__create_cellset__(`mdx: str`, `sandbox_name: str = None`, `**kwargs`) → str
**Execute MDX in order to create cellset at server. return the cellset-id**
## Parameters:
|Parameter|Description|
|---|---|
|`mdx`|MDX Query, as string|
|`sandbox_name`|str|
## Returns: 


## CellService.create_cellset_from_view
__create_cellset_from_view__(`cube_name: str`, `view_name: str`, `private: bool`, `sandbox_name: str = None`, `**kwargs`) → str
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
__deactivate_transactionlog__(`*args`, `**kwargs`) → requests.models.Response
**Deactivate Transactionlog for one or many cubes**
## Parameters:
|Parameter|Description|
|---|---|
|`args`|one or many cube names|
## Returns:</th><td class="field-body">
## CellService.delete_cellset
__delete_cellset__(`cellset_id: str`, `sandbox_name: str = None`, `**kwargs`) → requests.models.Response
**Delete a cellset**
## Parameters:
|Parameter|Description|
|---|---|
|`cellset_id`||
|`sandbox_name`|str|
## Returns: 


## CellService.drop_non_updateable_cells
__drop_non_updateable_cells__(`cells: Dict[KT, VT], cube_name: str, dimensions: List[str]`)
## CellService.end_changeset
__end_changeset__(`change_set: str`) → requests.models.Response
**end a change set**
## Returns:</th><td class="field-body">Change set ID
## CellService.execute_mdx
__execute_mdx__(`mdx: str`, `cell_properties: List[str] = None`, `top: int = None`, `skip_contexts: bool = False`, `skip: int = None`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `element_unique_names: bool = True`, `skip_cell_properties: bool = False`, `use_compact_json: bool = False`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveTuplesDict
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
__execute_mdx_cellcount__(`mdx: str`, `sandbox_name: str = None`, `**kwargs`) → int
<dd><p>Execute MDX in order to understand how many cells are in a cellset.
Only return number of cells in the cellset. FAST!</p>
## Parameters:
|Parameter|Description|
|---|---|
|`mdx`|MDX Query, as string|
|`sandbox_name`|str|
## Returns: 
Number of Cells in the CellSet

## CellService.execute_mdx_csv
__execute_mdx_csv__(`mdx: str`, `top: int = None`, `skip: int = None`, `skip_zeros: bool = True`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `csv_dialect: Optional[csv.Dialect] = None`, `line_separator: str = '\r\n'`, `value_separator: str = '`, `'`, `sandbox_name: str = None`, `include_attributes: bool = False`, `use_iterative_json: bool = False`, `use_compact_json: bool = False`, `**kwargs`) → str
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
:return: String</p>

## CellService.execute_mdx_dataframe
__execute_mdx_dataframe__(`mdx: str`, `top: int = None`, `skip: int = None`, `skip_zeros: bool = True`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `include_attributes: bool = False`, `use_iterative_json: bool = False`, `use_compact_json: bool = False`, `**kwargs`) → pandas.core.frame.DataFrame
**Optimized for performance. Get Pandas DataFrame from MDX Query.**
<p>Takes all arguments from the pandas.read_csv method:
<a class="reference external" href="https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html">https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html</a></p>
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
:return: Pandas Dataframe</p>

## CellService.execute_mdx_dataframe_pivot
__execute_mdx_dataframe_pivot__(`mdx: str`, `dropna: bool = False`, `fill_value: bool = None`, `sandbox_name: str = None`) → pandas.core.frame.DataFrame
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
__execute_mdx_dataframe_shaped__(`mdx: str`, `sandbox_name: str = None`, `display_attribute: bool = False`, `**kwargs`) → pandas.core.frame.DataFrame
<dd><p>Retrieves data from cube in the shape of the query.
Dimensions on rows can be stacked. One dimension must be placed on columns. Title selections are ignored.</p>
## Parameters:
|Parameter|Description|
|---|---|
|`mdx`||
|`sandbox_name`|str|
|`display_attribute`|bool, show element name or first attribute from MDX PROPERTIES clause|
|`kwargs`||
## Returns: 


## CellService.execute_mdx_elements_value_dict
__execute_mdx_elements_value_dict__(`mdx: str`, `top: int = None`, `skip: int = None`, `skip_zeros: bool = True`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `element_separator: str = '|'`, `sandbox_name: str = None`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveDict
<dd><p>Optimized for performance. Get Dict from MDX Query.
:param mdx: Valid MDX Query
:param top: Int, number of cells to return (counting from top)
:param skip: Int, number of cells to skip (counting from top)
:param skip_zeros: skip zeros in cellset (irrespective of zero suppression in MDX / view)
:param skip_consolidated_cells: skip consolidated cells in cellset
:param skip_rule_derived_cells: skip rule derived cells in cellset
:param element_separator: separator for the dimension element combination
:param sandbox_name: str
:return: CaseAndSpaceInsensitiveDict {‘2020|Jan|Sales’: 2000, ‘2020|Feb|Sales’: 3000}</p>

## CellService.execute_mdx_raw
__execute_mdx_raw__(`mdx: str`, `cell_properties: Iterable[str] = None`, `elem_properties: Iterable[str] = None`, `member_properties: Iterable[str] = None`, `top: int = None`, `skip_contexts: bool = False`, `skip: int = None`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `include_hierarchies: bool = False`, `use_compact_json: bool = False`, `**kwargs`) → Dict[KT, VT]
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
__execute_mdx_rows_and_values__(`mdx: str`, `element_unique_names: bool = True`, `sandbox_name: str = None`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveTuplesDict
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
__execute_mdx_rows_and_values_string_set__(`mdx: str`, `exclude_empty_cells: bool = True`, `sandbox_name: str = None`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveSet
**Retrieve row element names and <strong>string</strong> cell values in a case and space insensitive set**
## Parameters:
|Parameter|Description|
|---|---|
|`exclude_empty_cells`||
|`mdx`||
|`sandbox_name`|str|
## Returns: 


## CellService.execute_mdx_ui_array
__execute_mdx_ui_array__(`mdx: str`, `elem_properties: Iterable[str] = None`, `member_properties: Iterable[str] = None`, `value_precision: int = 2`, `top: int = None`, `skip: int = None`, `sandbox_name: str = None`, `use_compact_json: bool = False`, `**kwargs`)
<dd><p>Useful for grids or charting libraries that want an array of cell values per row.
Returns 3-dimensional cell structure for tabbed grids or multiple charts.
Rows and pages are dicts, addressable by their name. Proper order of rows can be obtained in headers[1]
Example ‘cells’ return format:</p>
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
<p>},</p>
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
__execute_mdx_ui_dygraph__(`mdx: str`, `elem_properties: Iterable[str] = None`, `member_properties: Iterable[str] = None`, `value_precision: int = 2`, `top: int = None`, `skip: int = None`, `sandbox_name: str = None`, `use_compact_json: bool = False`, `**kwargs`) → Dict[KT, VT]
<dd><p>Execute MDX get dygraph dictionary
Useful for grids or charting libraries that want an array of cell values per column
Returns 3-dimensional cell structure for tabbed grids or multiple charts
Example ‘cells’ return format:</p>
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
<p>},</p>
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
__execute_mdx_values__(`mdx: str`, `sandbox_name: str = None`, `use_compact_json: bool = False`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `**kwargs`) → List[Union[str, float]]
<dd><p>Optimized for performance. Query only raw cell values.
Coordinates are omitted !</p>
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
__execute_unbound_process__(`process: TM1py.Objects.Process.Process`, `**kwargs`) → Tuple[bool, str, str]
## CellService.execute_view
__execute_view__(`cube_name: str`, `view_name: str`, `private: bool = False`, `cell_properties: Iterable[str] = None`, `top: int = None`, `skip_contexts: bool = False`, `skip: int = None`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `element_unique_names: bool = True`, `skip_cell_properties: bool = False`, `use_compact_json: bool = False`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveTuplesDict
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
__execute_view_cellcount__(`cube_name: str`, `view_name: str`, `private: bool = False`, `sandbox_name: str = None`, `**kwargs`) → int
<dd><p>Execute cube view in order to understand how many cells are in a cellset.
Only return number of cells in the cellset. FAST!</p>
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`|String, name of the cube|
|`view_name`|String, name of the view|
|`private`|True (private) or False (public)|
|`sandbox_name`|str|
## Returns: 


## CellService.execute_view_csv
__execute_view_csv__(`cube_name: str`, `view_name: str`, `private: bool = False`, `top: int = None`, `skip: int = None`, `skip_zeros: bool = True`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `csv_dialect: Optional[csv.Dialect] = None`, `line_separator: str = '\r\n'`, `value_separator: str = '`, `'`, `sandbox_name: str = None`, `use_iterative_json: bool = False`, `use_compact_json: bool = False`, `**kwargs`) → str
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
:return: String</p>

## CellService.execute_view_dataframe
__execute_view_dataframe__(`cube_name: str`, `view_name: str`, `private: bool = False`, `top: int = None`, `skip: int = None`, `skip_zeros: bool = True`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `use_iterative_json: bool = False`, `**kwargs`) → pandas.core.frame.DataFrame
<dd><p>Optimized for performance. Get Pandas DataFrame from an existing Cube View
Context dimensions are omitted in the resulting Dataframe !
Cells with Zero/null are omitted !</p>
<p>Takes all arguments from the pandas.read_csv method:
<a class="reference external" href="https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html">https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html</a></p>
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
:return: Pandas Dataframe</p>

## CellService.execute_view_dataframe_pivot
__execute_view_dataframe_pivot__(`cube_name: str`, `view_name: str`, `private: bool = False`, `dropna: bool = False`, `fill_value: bool = None`, `sandbox_name: str = None`, `**kwargs`) → pandas.core.frame.DataFrame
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
__execute_view_dataframe_shaped__(`cube_name: str`, `view_name: str`, `private: bool = False`, `sandbox_name: str = None`, `**kwargs`) → pandas.core.frame.DataFrame
<dd><p>Retrieves data from cube in the shape of the query.
Dimensions on rows can be stacked. One dimension must be placed on columns. Title selections are ignored.</p>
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
__execute_view_elements_value_dict__(`cube_name: str`, `view_name: str`, `private: bool = False`, `top: int = None`, `skip: int = None`, `skip_zeros: bool = True`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `element_separator: str = '|'`, `sandbox_name: str = None`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveDict
<dd><p>Optimized for performance. Get a Dict(tuple, value) from an existing Cube View
Context dimensions are omitted in the resulting Dataframe !
Cells with Zero/null are omitted by default, but still configurable!</p>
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
__execute_view_raw__(`cube_name: str`, `view_name: str`, `private: bool = False`, `cell_properties: Iterable[str] = None`, `elem_properties: Iterable[str] = None`, `member_properties: Iterable[str] = None`, `top: int = None`, `skip_contexts: bool = False`, `skip: int = None`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `use_compact_json: bool = False`, `**kwargs`) → Dict[KT, VT]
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
__execute_view_rows_and_values__(`cube_name: str`, `view_name: str`, `private: bool = False`, `element_unique_names: bool = True`, `sandbox_name: str = None`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveTuplesDict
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
__execute_view_rows_and_values_string_set__(`cube_name: str`, `view_name: str`, `private: bool = False`, `exclude_empty_cells: bool = True`, `sandbox_name: str = None`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveSet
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
__execute_view_ui_array__(`cube_name: str`, `view_name: str`, `private: bool = False`, `elem_properties: Iterable[str] = None`, `member_properties: Iterable[str] = None`, `value_precision: int = 2`, `top: int = None`, `skip: int = None`, `sandbox_name: str = None`, `use_compact_json: bool = False`, `**kwargs`)
<dd><p>Useful for grids or charting libraries that want an array of cell values per row.
Returns 3-dimensional cell structure for tabbed grids or multiple charts.
Rows and pages are dicts, addressable by their name. Proper order of rows can be obtained in headers[1]
Example ‘cells’ return format:</p>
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
<p>},</p>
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
__execute_view_ui_dygraph__(`cube_name: str`, `view_name: str`, `private: bool = False`, `elem_properties: Iterable[str] = None`, `member_properties: Iterable[str] = None`, `value_precision: int = 2`, `top: int = None`, `skip: int = None`, `sandbox_name: str = None`, `use_compact_json: bool = False`, `**kwargs`)
<dd><p>Useful for grids or charting libraries that want an array of cell values per row.
Returns 3-dimensional cell structure for tabbed grids or multiple charts.
Rows and pages are dicts, addressable by their name. Proper order of rows can be obtained in headers[1]
Example ‘cells’ return format:</p>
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
<p>},</p>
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
__execute_view_values__(`cube_name: str`, `view_name: str`, `private: bool = False`, `sandbox_name: str = None`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `use_compact_json: bool = False`, `**kwargs`) → List[Union[str, float]]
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
__extract_cellset__(`cellset_id: str`, `cell_properties: Iterable[str] = None`, `top: int = None`, `skip: int = None`, `delete_cellset: bool = True`, `skip_contexts: bool = False`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `element_unique_names: bool = True`, `skip_cell_properties: bool = False`, `use_compact_json: bool = False`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveTuplesDict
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
__extract_cellset_cellcount__(`cellset_id: str`, `sandbox_name: str = None`, `**kwargs`) → int
**Retrieve number of cells in the cellset**
## Parameters:
|Parameter|Description|
|---|---|
|`cellset_id`||
|`sandbox_name`|str|
|`kwargs`||
## Returns: 


## CellService.extract_cellset_cells_raw
__extract_cellset_cells_raw__(`cellset_id: str`, `cell_properties: Iterable[str] = None`, `top: int = None`, `skip: int = None`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `**kwargs`)
## CellService.extract_cellset_composition
__extract_cellset_composition__(`cellset_id: str`, `sandbox_name: str = None`, `**kwargs`)
**Retrieve composition of dimensions on the axes in the cellset**
## Parameters:
|Parameter|Description|
|---|---|
|`cellset_id`||
|`kwargs`||
|`sandbox_name`|str|
## Returns: 


## CellService.extract_cellset_csv
__extract_cellset_csv__(`cellset_id: str`, `top: int = None`, `skip: int = None`, `skip_zeros: bool = True`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `csv_dialect: Optional[csv.Dialect] = None`, `line_separator: str = '\r\n'`, `value_separator: str = '`, `'`, `sandbox_name: str = None`, `include_attributes: bool = False`, `use_compact_json: bool = False`, `include_headers: bool = True`, `**kwargs`) → str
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
:return: Raw format from TM1.</p>

## CellService.extract_cellset_csv_iter_json
__extract_cellset_csv_iter_json__(`cellset_id: str`, `top: int = None`, `skip: int = None`, `skip_zeros: bool = True`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `csv_dialect: Optional[csv.Dialect] = None`, `line_separator: str = '\r\n'`, `value_separator: str = '`, `'`, `sandbox_name: str = None`, `include_attributes: bool = False`, `**kwargs`) → str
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
:return: Raw format from TM1.</p>

## CellService.extract_cellset_dataframe
__extract_cellset_dataframe__(`cellset_id: str`, `top: int = None`, `skip: int = None`, `skip_zeros: bool = True`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `include_attributes: bool = False`, `use_iterative_json: bool = False`, `use_compact_json: bool = False`, `**kwargs`) → pandas.core.frame.DataFrame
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
:return:</p>

## CellService.extract_cellset_dataframe_pivot
__extract_cellset_dataframe_pivot__(`cellset_id: str`, `dropna: bool = False`, `fill_value: bool = False`, `sandbox_name: str = None`, `use_compact_json: bool = False`, `**kwargs`) → pandas.core.frame.DataFrame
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
__extract_cellset_dataframe_shaped__(`cellset_id: str`, `sandbox_name: str = None`, `display_attribute: bool = False`, `**kwargs`) → pandas.core.frame.DataFrame
<dd><p>Retrieves data from cellset in the shape of the query.
Dimensions on rows can be stacked. One dimension must be placed on columns. Title selections are ignored.</p>
<p>:param cellset_id
:param sandbox_name: str
:param display_attribute: bool, show element name or first attribute from MDX PROPERTIES clause</p>

## CellService.extract_cellset_metadata_raw
__extract_cellset_metadata_raw__(`cellset_id: str`, `elem_properties: Iterable[str] = None`, `member_properties: Iterable[str] = None`, `top: int = None`, `skip: int = None`, `skip_contexts: bool = False`, `include_hierarchies: bool = False`, `sandbox_name: str = None`, `**kwargs`)
## CellService.extract_cellset_raw
__extract_cellset_raw__(`cellset_id: str`, `cell_properties: Iterable[str] = None`, `elem_properties: Iterable[str] = None`, `member_properties: Iterable[str] = None`, `top: int = None`, `skip: int = None`, `skip_contexts: bool = False`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `include_hierarchies: bool = False`, `use_compact_json: bool = False`, `**kwargs`) → Dict[KT, VT]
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
__extract_cellset_raw_response__(`cellset_id: str`, `cell_properties: Iterable[str] = None`, `elem_properties: Iterable[str] = None`, `member_properties: Iterable[str] = None`, `top: int = None`, `skip: int = None`, `skip_contexts: bool = False`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `sandbox_name: str = None`, `include_hierarchies: bool = False`, `**kwargs`) → requests.models.Response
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
__extract_cellset_rows_and_values__(`cellset_id: str`, `element_unique_names: bool = True`, `sandbox_name: str = None`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveTuplesDict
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
__extract_cellset_values__(`cellset_id: str`, `sandbox_name: str = None`, `use_compact_json: bool = False`, `skip_zeros: bool = False`, `skip_consolidated_cells: bool = False`, `skip_rule_derived_cells: bool = False`, `**kwargs`) → List[Union[str, float]]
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
__generate_enable_sandbox_ti__(`sandbox_name`)
## CellService.get_cellset_cells_count
__get_cellset_cells_count__(`mdx: str`) → int
**Execute MDX in order to understand how many cells are in a cellset**
## Parameters:
|Parameter|Description|
|---|---|
|`mdx`|MDX Query, as string|
## Returns:</th><td class="field-body">Number of Cells in the CellSet
## CellService.get_cube_service
__get_cube_service__()
## CellService.get_dimension_names_for_writing
__get_dimension_names_for_writing__(`cube_name: str`, `**kwargs`) → List[str]
**Get dimensions of a cube. Skip sandbox dimension**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`||
|`kwargs`||
## Returns: 


## CellService.get_element_service
__get_element_service__()
## CellService.get_elements_from_all_measure_hierarchies
__get_elements_from_all_measure_hierarchies__(`cube_name: str`) → Dict[str, str]
## CellService.get_error_log_file_content
__get_error_log_file_content__(`file_name: str`, `**kwargs`) → str
## CellService.get_value
__get_value__(`cube_name: str`, `element_string: str`, `dimensions: List[str] = None`, `sandbox_name: str = None`, `**kwargs`) → Union[str, float]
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
__get_view_content__(`cube_name: str`, `view_name: str`, `cell_properties: Iterable[str] = None`, `private: bool = False`, `top: int = None`)
## CellService.relative_proportional_spread
__relative_proportional_spread__(`value: float, cube: str, unique_element_names: Iterable[str], reference_unique_element_names: Iterable[str], reference_cube: str = None, sandbox_name: str = None, **kwargs`) → requests.models.Response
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
__sandbox_exists__(`sandbox_name`) → bool
## CellService.trace_cell_calculation
__trace_cell_calculation__(`cube_name: str, elements: Union[Iterable[T_co], str], dimensions: Iterable[str] = None, sandbox_name: str = None, depth: int = 1, **kwargs`) → Dict[KT, VT]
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
:return: trace json string</p>

## CellService.trace_cell_feeders
__trace_cell_feeders__(`cube_name: str, elements: Union[Iterable[T_co], str], dimensions: Iterable[str] = None, sandbox_name: str = None, **kwargs`) → Dict[KT, VT]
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
:return: feeder trace</p>

## CellService.transaction_log_is_active
__transaction_log_is_active__(`cube_name: str`) → bool
## CellService.undo_changeset
__undo_changeset__(`changeset: str`) → requests.models.Response
**undo a changeset. Similar to rolling back transactions.**
## Returns:</th><td class="field-body">Change set ID
## CellService.update_cellset
__update_cellset__(`cellset_id: str, values: Iterable[T_co], sandbox_name: str = None, changeset: str = None, **kwargs`) → requests.models.Response
**Write values into cellset**
<p>Number of values must match the number of cells in the cellset</p>
## Parameters:
|Parameter|Description|
|---|---|
|`cellset_id`||
|`values`|iterable with Numeric and String values|
|`sandbox_name`|str|
|`changeset`||
## Returns: 


## CellService.write
__write__(`cube_name: str, cellset_as_dict: Dict[KT, VT], dimensions: Iterable[str] = None, increment: bool = False, deactivate_transaction_log: bool = False, reactivate_transaction_log: bool = False, sandbox_name: str = None, use_ti=False, use_changeset: bool = False, precision: int = None, skip_non_updateable: bool = False, measure_dimension_elements: Dict[KT, VT] = None, **kwargs`) → Optional[str]
**Write values to a cube**
<p>Same signature as <cite>write_values</cite> method, but faster since it uses <cite>write_values_through_cellset</cite>
behind the scenes.</p>
<p>Supports incrementing cell values through optional <cite>increment</cite> argument
Spreading through spreading shortcuts is not supported!</p>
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
:return: changeset or None</p>

## CellService.write_async
__write_async__(`cube_name: str, cells: Dict[KT, VT], slice_size: int, max_workers: int, dimensions: Iterable[str] = None, increment: bool = False, deactivate_transaction_log: bool = False, reactivate_transaction_log: bool = False, sandbox_name: str = None, precision: int = None, measure_dimension_elements: Dict[KT, VT] = None, **kwargs`) → Optional[str]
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
:return:</p>

## CellService.write_dataframe
__write_dataframe__(`cube_name: str`, `data: pandas.core.frame.DataFrame`, `dimensions: Iterable[str] = None`, `increment: bool = False`, `deactivate_transaction_log: bool = False`, `reactivate_transaction_log: bool = False`, `sandbox_name: str = None`, `use_ti: bool = False`, `use_changeset: bool = False`, `precision: int = None`, `skip_non_updateable: bool = False`, `measure_dimension_elements: Dict[KT`, `VT] = None`, `sum_numeric_duplicates: bool = True`, `**kwargs`) → str
<dd><p>Function expects same shape as <cite>execute_mdx_dataframe</cite> returns.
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
:return: changeset or None</p>

## CellService.write_dataframe_async
__write_dataframe_async__(`cube_name: str`, `data: pandas.core.frame.DataFrame`, `slice_size_of_dataframe: int`, `max_workers: int`, `dimensions: Iterable[str] = None`, `increment: bool = False`, `sandbox_name: str = None`, `deactivate_transaction_log: bool = False`, `reactivate_transaction_log: bool = False`, `**kwargs`)
<dd><p>Write DataFrame into a cube using unbound TI processes in a multi-threading way. Requires admin permissions.
For a DataFrame with &gt; 1,000,000 rows, this function will at least save half of runtime compared with <cite>write_dataframe</cite> function.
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
:return: the Future’s result or raise exception.</p>

## CellService.write_through_cellset
__write_through_cellset__(`cube_name: str, cellset_as_dict: Dict[KT, VT], dimensions: Iterable[str] = None, increment: bool = False, deactivate_transaction_log: bool = False, reactivate_transaction_log: bool = False, sandbox_name: str = None, use_changeset: bool = False, skip_non_updateable: bool = False, **kwargs`) → str
## CellService.write_through_unbound_process
__write_through_unbound_process__(`cube_name: str, cellset_as_dict: Dict[KT, VT], increment: bool = False, sandbox_name: str = None, precision: int = None, skip_non_updateable: bool = False, measure_dimension_elements: Dict[KT, VT] = None, is_attribute_cube: bool = None, **kwargs`)
<dd><p>Writes data back to TM1 via an unbound TI process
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
:return: Success: bool, Messages: list, ChangeSet: None</p>

## CellService.write_value
__write_value__(`value: Union[str, float], cube_name: str, element_tuple: Iterable[T_co], dimensions: Iterable[str] = None, sandbox_name: str = None, **kwargs`) → requests.models.Response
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
__write_values__(`cube_name: str, cellset_as_dict: Dict[KT, VT], dimensions: Iterable[str] = None, sandbox_name: str = None, changeset: str = None, **kwargs`) → str
**Write values to a cube**
<p>For cellsets with &gt; 1000 cells look into <cite>write</cite> or <cite>write_values_through_cellset</cite>
Supports spreading shortcuts</p>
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
__write_values_through_cellset__(`mdx: str, values: Iterable[T_co], increment: bool = False, sandbox_name: str = None, **kwargs`) → str
**Significantly faster than write_values function**
<p>Cellset gets created according to MDX Expression. For instance:
[[61, 29 ,13],
[42, 54, 15],
[17, 28, 81]]</p>
<p>Each value in the cellset can be addressed through its position: The ordinal integer value.
Ordinal-enumeration goes from top to bottom from left to right
Number 61 has Ordinal 0, 29 has Ordinal 1, etc.</p>
<p>The order of the iterable determines the insertion point in the cellset.
For instance:
[91, 85, 72, 68, 51, 42, 35, 28, 11]</p>
<p>would lead to:
[[91, 85 ,72],
[68, 51, 42],
[35, 28, 11]]</p>
<p>When writing large datasets into TM1 Cubes it can be convenient to call this function asynchronously.</p>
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
<em class="property">class `<code class="descclassname">TM1py.</code>__ChoreService__(`rest: TM1py.Services.RestService.RestService`)
**Service to handle Object Updates for TM1 Chores**
## ChoreService.activate
__activate__(`chore_name: str`, `**kwargs`) → requests.models.Response
<dd><p>activate chore on TM1 Server
:param chore_name:
:return: response</p>

## ChoreService.create
__create__(`chore: TM1py.Objects.Chore.Chore`, `**kwargs`) → requests.models.Response
<dd><p>create a chore
:param chore: instance of TM1py.Chore
:return:</p>

## ChoreService.deactivate
__deactivate__(`chore_name: str`, `**kwargs`) → requests.models.Response
<dd><p>deactivate chore on TM1 Server
:param chore_name:
:return: response</p>

## ChoreService.delete
__delete__(`chore_name: str`, `**kwargs`) → requests.models.Response
<dd><p>delete chore in TM1
:param chore_name:
:return: response</p>

## ChoreService.execute_chore
__execute_chore__(`chore_name: str`, `**kwargs`) → requests.models.Response
<dd><p>Ask TM1 Server to execute a chore
:param chore_name: String, name of the chore to be executed
:return: the response</p>

## ChoreService.exists
__exists__(`chore_name: str`, `**kwargs`) → bool
**Check if Chore exists**
## Parameters:
|Parameter|Description|
|---|---|
|`chore_name`||
## Returns:</th><td class="field-body">
## ChoreService.get
__get__(`chore_name: str`, `**kwargs`) → TM1py.Objects.Chore.Chore
<dd><p>Get a chore from the TM1 Server
:param chore_name:
:return: instance of TM1py.Chore</p>

## ChoreService.get_all
__get_all__(`**kwargs`) → List[TM1py.Objects.Chore.Chore]
<dd><p>get a List of all Chores
:return: List of TM1py.Chore</p>

## ChoreService.get_all_names
__get_all_names__(`**kwargs`) → List[str]
<dd><p>get a List of all Chores
:return: List of TM1py.Chore</p>

## ChoreService.search_for_parameter_value
__search_for_parameter_value__(`parameter_value: str`, `**kwargs`) → List[TM1py.Objects.Chore.Chore]
<dd><dl class="docutils">
<dt>Return chore details for any/all chores that have a specified value set in the chore parameter settings</dt>
<dd><a href="#id7"><span class="problematic" id="id8">*</a>this will NOT check the process parameter default, rather the defined parameter value saved in the chore</dd>
</dl>
## Parameters:
|Parameter|Description|
|---|---|
|`parameter_value`|string, will search wildcard for string in parameter value using Contains(string)|

## ChoreService.search_for_process_name
__search_for_process_name__(`process_name: str`, `**kwargs`) → List[TM1py.Objects.Chore.Chore]
**Return chore details for any/all chores that contain specified process name in tasks**
## Parameters:
|Parameter|Description|
|---|---|
|`process_name`|string, a valid ti process name; spaces will be elimniated|

## ChoreService.set_local_start_time
__set_local_start_time__(`chore_name: str`, `date_time: datetime.datetime`, `**kwargs`) → requests.models.Response
<dd><p>Makes Server crash if chore is activated (10.2.2 FP6) :)
:param chore_name:
:param date_time:
:return:</p>

## ChoreService.update
__update__(`chore: TM1py.Objects.Chore.Chore`, `**kwargs`)
<dd><p>update chore on TM1 Server
does not update: DST Sensitivity!
:param chore:
:return:</p>

## ChoreService.update_or_create
__update_or_create__(`chore: TM1py.Objects.Chore.Chore`, `**kwargs`) → requests.models.Response
<dl class="staticmethod">
## ChoreService.zfill_two
<em class="property">static `__zfill_two__(`number: int`) → str
**Pad an int with zeros on the left two create two digit string**
## Parameters:
|Parameter|Description|
|---|---|
|`number`||
## Returns:</th><td class="field-body">

## CubeService
<em class="property">class `<code class="descclassname">TM1py.</code>__CubeService__(`rest: TM1py.Services.RestService.RestService`)
**Service to handle Object Updates for TM1 Cubes**
## CubeService.check_rules
__check_rules__(`cube_name: str`, `**kwargs`) → requests.models.Response
**Check rules syntax for existing cube on TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`|name of a cube|
## Returns:</th><td class="field-body">response
## CubeService.create
__create__(`cube: TM1py.Objects.Cube.Cube`, `**kwargs`) → requests.models.Response
**create new cube on TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`cube`|instance of TM1py.Cube|
## Returns:</th><td class="field-body">response
## CubeService.delete
__delete__(`cube_name: str`, `**kwargs`) → requests.models.Response
**Delete a cube in TM1**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`||
## Returns:</th><td class="field-body">response
## CubeService.exists
__exists__(`cube_name: str`, `**kwargs`) → bool
**Check if a cube exists. Return boolean.**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`||
## Returns:</th><td class="field-body">Boolean
## CubeService.get
__get__(`cube_name: str`, `**kwargs`) → TM1py.Objects.Cube.Cube
**get cube from TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`||
## Returns:</th><td class="field-body">instance of TM1py.Cube
## CubeService.get_all
__get_all__(`**kwargs`) → List[TM1py.Objects.Cube.Cube]
**get all cubes from TM1 Server as TM1py.Cube instances**
## Returns:</th><td class="field-body">List of TM1py.Cube instances
## CubeService.get_all_names
__get_all_names__(`skip_control_cubes: bool = False`, `**kwargs`) → List[str]
**Ask TM1 Server for list of all cube names**
## Returns:</th><td class="field-body">List of Strings
## CubeService.get_all_names_with_rules
__get_all_names_with_rules__(`skip_control_cubes: bool = False`, `**kwargs`) → List[str]
**Ask TM1 Server for list of all cube names that have rules**
## Returns:</th><td class="field-body">List of Strings
## CubeService.get_all_names_without_rules
__get_all_names_without_rules__(`skip_control_cubes: bool = False`, `**kwargs`) → List[str]
<dd><p>Ask TM1 Server for list of all cube names that do not have rules
:skip_control_cubes: bool, True will exclude control cubes from list
:return: List of Strings</p>

## CubeService.get_control_cubes
__get_control_cubes__(`**kwargs`) → List[TM1py.Objects.Cube.Cube]
**Get all Cubes with } prefix from TM1 Server as TM1py.Cube instances**
## Returns:</th><td class="field-body">List of TM1py.Cube instances
## CubeService.get_dimension_names
__get_dimension_names__(`cube_name: str`, `skip_sandbox_dimension: bool = True`, `**kwargs`) → List[str]
**get name of the dimensions of a cube in their correct order**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`||
|`skip_sandbox_dimension`||
## Returns: 
List : [dim1, dim2, dim3, etc.]

## CubeService.get_last_data_update
__get_last_data_update__(`cube_name: str`, `**kwargs`) → str
## CubeService.get_measure_dimension
__get_measure_dimension__(`cube_name: str`, `**kwargs`) → str
## CubeService.get_model_cubes
__get_model_cubes__(`**kwargs`) → List[TM1py.Objects.Cube.Cube]
**Get all Cubes without } prefix from TM1 Server as TM1py.Cube instances**
## Returns:</th><td class="field-body">List of TM1py.Cube instances
## CubeService.get_number_of_cubes
__get_number_of_cubes__(`skip_control_cubes: bool = False`, `**kwargs`) → int
**Ask TM1 Server for count of cubes**
## Returns:</th><td class="field-body">int, count
## CubeService.get_random_intersection
__get_random_intersection__(`cube_name: str`, `unique_names: bool = False`) → List[str]
<dd><p>Get a random Intersection in a cube
used mostly for regression testing.
Not optimized, in terms of performance. Function Loads ALL elements for EACH dim…</p>
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`||
|`unique_names`|unique names instead of plain element names|
## Returns: 
List of elements

## CubeService.get_storage_dimension_order
__get_storage_dimension_order__(`cube_name: str`, `**kwargs`) → List[str]
**Get the storage dimension order of a cube**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`||
## Returns:</th><td class="field-body">List of dimension names
## CubeService.load
__load__(`cube_name: str`, `**kwargs`) → requests.models.Response
**Load the cube into memory on the server**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`||
## Returns:</th><td class="field-body">
## CubeService.lock
__lock__(`cube_name: str`, `**kwargs`) → requests.models.Response
**Locks the cube to prevent any users from modifying it**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`||
## Returns:</th><td class="field-body">
## CubeService.search_for_dimension
__search_for_dimension__(`dimension_name: str`, `skip_control_cubes: bool = False`, `**kwargs`) → List[str]
**Ask TM1 Server for list of cube names that contain specific dimension**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`|string, valid dimension name (case insensitive)|
|`skip_control_cubes`|bool, True will exclude control cubes from result|

## CubeService.search_for_dimension_substring
__search_for_dimension_substring__(`substring: str`, `skip_control_cubes: bool = False`, `**kwargs`) → Dict[str, List[str]]
**Ask TM1 Server for a dictinary of cube names with the dimension whose name contains the substring**
## Parameters:
|Parameter|Description|
|---|---|
|`substring`|string to search for in dim name|
|`skip_control_cubes`|bool, True will exclude control cubes from result|

## CubeService.search_for_rule_substring
__search_for_rule_substring__(`substring: str`, `skip_control_cubes: bool = False`, `case_insensitive=True`, `space_insensitive=True`, `**kwargs`) → List[TM1py.Objects.Cube.Cube]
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
__unload__(`cube_name: str`, `**kwargs`) → requests.models.Response
**Unload the cube from memory**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`||
## Returns:</th><td class="field-body">
## CubeService.unlock
__unlock__(`cube_name: str`, `**kwargs`) → requests.models.Response
**Unlocks the cube to allow modifications**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`||
## Returns:</th><td class="field-body">
## CubeService.update
__update__(`cube: TM1py.Objects.Cube.Cube`, `**kwargs`) → requests.models.Response
**Update existing cube on TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`cube`|instance of TM1py.Cube|
## Returns:</th><td class="field-body">response
## CubeService.update_or_create
__update_or_create__(`cube: TM1py.Objects.Cube.Cube`, `**kwargs`) → requests.models.Response
**update if exists else create**
## Parameters:
|Parameter|Description|
|---|---|
|`cube`||
## Returns:</th><td class="field-body">
## CubeService.update_storage_dimension_order
__update_storage_dimension_order__(`cube_name: str, dimension_names: Iterable[str]`) → float
**Update the storage dimension order of a cube**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`||
|`dimension_names`||
## Returns: 
Float: -23.076489699337078 (percent change in memory usage)


## DimensionService
<em class="property">class `<code class="descclassname">TM1py.</code>__DimensionService__(`rest: TM1py.Services.RestService.RestService`)
**Service to handle Object Updates for TM1 Dimensions**
## DimensionService.create
__create__(`dimension: TM1py.Objects.Dimension.Dimension`, `**kwargs`) → requests.models.Response
**Create a dimension**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension`|instance of TM1py.Dimension|
## Returns:</th><td class="field-body">response
## DimensionService.create_element_attributes_through_ti
__create_element_attributes_through_ti__(`dimension: TM1py.Objects.Dimension.Dimension`, `**kwargs`)
<dd><p>:param dimension. Instance of TM1py.Objects.Dimension class
:return:</p>

## DimensionService.delete
__delete__(`dimension_name: str`, `**kwargs`) → requests.models.Response
**Delete a dimension**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`|Name of the dimension|
## Returns:</th><td class="field-body">
## DimensionService.execute_mdx
__execute_mdx__(`dimension_name: str`, `mdx: str`, `**kwargs`) → List[T]
<dd><p>Execute MDX against Dimension. 
Requires }ElementAttributes_ Cube of the dimension to exist !</p>
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`|Name of the Dimension|
|`mdx`|valid Dimension-MDX Statement|
## Returns: 
List of Element names

## DimensionService.exists
__exists__(`dimension_name: str`, `**kwargs`) → bool
**Check if dimension exists**
## Returns:</th><td class="field-body">
## DimensionService.get
__get__(`dimension_name: str`, `**kwargs`) → TM1py.Objects.Dimension.Dimension
**Get a Dimension**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
## Returns:</th><td class="field-body">
## DimensionService.get_all_names
__get_all_names__(`skip_control_dims: bool = False`, `**kwargs`) → List[str]
**Ask TM1 Server for list of all dimension names**
## Returns:</th><td class="field-body">List of Strings
## DimensionService.get_number_of_dimensions
__get_number_of_dimensions__(`skip_control_dims: bool = False`, `**kwargs`) → int
**Ask TM1 Server for number of dimensions**
## Returns:</th><td class="field-body">Number of dimensions
## DimensionService.update
__update__(`dimension: TM1py.Objects.Dimension.Dimension`, `**kwargs`)
**Update an existing dimension**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension`|instance of TM1py.Dimension|
## Returns:</th><td class="field-body">None
## DimensionService.update_or_create
__update_or_create__(`dimension: TM1py.Objects.Dimension.Dimension`, `**kwargs`)
**update if exists else create**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension`||
## Returns:</th><td class="field-body">

## ElementService
<em class="property">class `<code class="descclassname">TM1py.</code>__ElementService__(`rest: TM1py.Services.RestService.RestService`)
**Service to handle Object Updates for TM1 Dimension (resp. Hierarchy) Elements**
## ElementService.add_edges
__add_edges__(`dimension_name: str, hierarchy_name: str = None, edges: Dict[Tuple[str, str], int] = None, **kwargs`) → requests.models.Response
**Add Edges to hierarchy. Fails if one edge already exists.**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`edges`||
## Returns: 


## ElementService.add_element_attributes
__add_element_attributes__(`dimension_name: str, hierarchy_name: str, element_attributes: List[TM1py.Objects.ElementAttribute.ElementAttribute], **kwargs`)
**Add element attributes to hierarchy. Fails if one element attribute already exists.**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`element_attributes`||
## Returns: 


## ElementService.add_elements
__add_elements__(`dimension_name: str, hierarchy_name: str, elements: List[TM1py.Objects.Element.Element], **kwargs`)
**Add elements to hierarchy. Fails if one element already exists.**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`elements`||
## Returns: 


## ElementService.attribute_cube_exists
__attribute_cube_exists__(`dimension_name: str`, `**kwargs`) → bool
## ElementService.create
__create__(`dimension_name: str`, `hierarchy_name: str`, `element: TM1py.Objects.Element.Element`, `**kwargs`) → requests.models.Response
## ElementService.create_element_attribute
__create_element_attribute__(`dimension_name: str`, `hierarchy_name: str`, `element_attribute: TM1py.Objects.ElementAttribute.ElementAttribute`, `**kwargs`) → requests.models.Response
**like AttrInsert**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`element_attribute`|instance of TM1py.ElementAttribute|
## Returns: 


## ElementService.delete
__delete__(`dimension_name: str`, `hierarchy_name: str`, `element_name: str`, `**kwargs`) → requests.models.Response
## ElementService.delete_element_attribute
__delete_element_attribute__(`dimension_name: str`, `hierarchy_name: str`, `element_attribute: str`, `**kwargs`) → requests.models.Response
**like AttrDelete**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`element_attribute`|instance of TM1py.ElementAttribute|
## Returns: 


## ElementService.element_is_ancestor
__element_is_ancestor__(`dimension_name: str`, `hierarchy_name: str`, `ancestor_name: str`, `element_name: str`, `method: str = None`) → bool
**Element is Ancestor**
<p>:Note, unlike the related function in TM1 (<cite>ELISANC</cite> or <cite>ElementIsAncestor</cite>), this function will return False
if an invalid element is passed; but will raise an exception if an invalid dimension, or hierarchy is passed</p>
<p>For <cite>method</cite> you can pass 3 three values
value <cite>TI</cite> performs best, but requires admin permissions
Value ‘TM1DrillDownMember’ performs well when element is a leaf.
Value ‘Descendants’ performs well when <cite>ancestor_name</cite> and <cite>element_name</cite> are Consolidations.</p>
<p>If no value is passed, function defaults to ‘TI’ for user with admin permissions
and ‘TM1DrillDownMember’ for users without admin permissions</p>

## ElementService.element_is_parent
__element_is_parent__(`dimension_name: str`, `hierarchy_name: str`, `parent_name: str`, `element_name: str`) → bool
<dd><p>Element is Parent
:Note, unlike the related function in TM1 (ELISPAR or ElementIsParent), this function will return False
:if an invalid element is passed;
:but will raise an exception if an invalid dimension, or hierarchy is passed</p>

## ElementService.execute_set_mdx
__execute_set_mdx__(`mdx: str`, `top_records: Optional[int] = None`, `member_properties: Optional[Iterable[str]] = ('Name'`, `'Weight')`, `parent_properties: Optional[Iterable[str]] = ('Name'`, `'UniqueName')`, `element_properties: Optional[Iterable[str]] = ('Type'`, `'Level')`, `**kwargs`) → List[T]
<dd><p>:method to execute an MDX statement against a dimension
:param mdx: valid dimension mdx statement
:param top_records: number of records to return, default: all elements no limit
:param member_properties: list of member properties (e.g., Name, UniqueName, Type, Weight, Attributes/Color)
to return, will always return the Name property
:param parent_properties: list of parent properties (e.g., Name, UniqueName, Type, Weight, Attributes/Color)</p>
<blockquote>
<div>to return, can be None or empty</blockquote>
## Parameters:
|Parameter|Description|
|---|---|
|`element_properties`|list of element properties (e.g., Name, UniqueName, Type, Level, Index,|
<p>Attributes/Color) to return, can be empty
:return: dictionary of members, unique names, weights, types, and parents</p>

## ElementService.exists
__exists__(`dimension_name: str`, `hierarchy_name: str`, `element_name: str`, `**kwargs`) → bool
## ElementService.get
__get__(`dimension_name: str`, `hierarchy_name: str`, `element_name: str`, `**kwargs`) → TM1py.Objects.Element.Element
## ElementService.get_alias_element_attributes
__get_alias_element_attributes__(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → List[str]
<dd>## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
## Returns: 


## ElementService.get_all_element_identifiers
__get_all_element_identifiers__(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveSet
**Get all element names and alias values in a hierarchy**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
## Returns: 


## ElementService.get_all_leaf_element_identifiers
__get_all_leaf_element_identifiers__(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveSet
**Get all element names and alias values for leaf elements in a hierarchy**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
## Returns: 


## ElementService.get_attribute_of_elements
__get_attribute_of_elements__(`dimension_name: str`, `hierarchy_name: str`, `attribute: str`, `elements: Union[str`, `List[str]] = None`, `exclude_empty_cells: bool = True`, `element_unique_names: bool = False`) → dict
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
__get_consolidated_element_names__(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → List[str]
## ElementService.get_consolidated_elements
__get_consolidated_elements__(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → List[TM1py.Objects.Element.Element]
## ElementService.get_edges
__get_edges__(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → Dict[Tuple[str, str], int]
## ElementService.get_element_attribute_names
__get_element_attribute_names__(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → List[str]
**Get element attributes from hierarchy**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
## Returns: 


## ElementService.get_element_attributes
__get_element_attributes__(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → List[TM1py.Objects.ElementAttribute.ElementAttribute]
**Get element attributes from hierarchy**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
## Returns: 


## ElementService.get_element_identifiers
__get_element_identifiers__(`dimension_name: str, hierarchy_name: str, elements: Union[str, List[str]], **kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveSet
**Get all element names and alias values for a set of elements in a hierarchy**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`elements`|MDX (Set) expression or iterable of elements|
## Returns: 


## ElementService.get_element_names
__get_element_names__(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → List[str]
**Get all element names**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
## Returns: 
Generator of element-names

## ElementService.get_element_principal_name
__get_element_principal_name__(`dimension_name: str`, `hierarchy_name: str`, `element_name: str`, `**kwargs`) → str
## ElementService.get_element_types
__get_element_types__(`dimension_name: str`, `hierarchy_name: str`, `skip_consolidations: bool = False`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveDict
## ElementService.get_element_types_from_all_hierarchies
__get_element_types_from_all_hierarchies__(`dimension_name: str`, `skip_consolidations: bool = False`, `**kwargs`) → TM1py.Utils.Utils.CaseAndSpaceInsensitiveDict
## ElementService.get_elements
__get_elements__(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → List[TM1py.Objects.Element.Element]
## ElementService.get_elements_by_level
__get_elements_by_level__(`dimension_name: str`, `hierarchy_name: str`, `level: int`, `**kwargs`) → List[str]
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
__get_elements_filtered_by_attribute__(`dimension_name: str, hierarchy_name: str, attribute_name: str, attribute_value: Union[str, float], **kwargs`) → List[str]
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
__get_elements_filtered_by_wildcard__(`dimension_name: str`, `hierarchy_name: str`, `wildcard: str`, `level: int = None`, `**kwargs`) → List[str]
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
__get_leaf_element_names__(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → List[str]
## ElementService.get_leaf_elements
__get_leaf_elements__(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → List[TM1py.Objects.Element.Element]
## ElementService.get_leaves_under_consolidation
__get_leaves_under_consolidation__(`dimension_name: str`, `hierarchy_name: str`, `consolidation: str`, `max_depth: int = None`, `**kwargs`) → List[str]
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
__get_level_names__(`dimension_name: str`, `hierarchy_name: str`, `descending: bool = True`, `**kwargs`) → List[str]
## ElementService.get_levels_count
__get_levels_count__(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → int
## ElementService.get_members_under_consolidation
__get_members_under_consolidation__(`dimension_name: str`, `hierarchy_name: str`, `consolidation: str`, `max_depth: int = None`, `leaves_only: bool = False`, `**kwargs`) → List[str]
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
__get_number_of_consolidated_elements__(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → int
## ElementService.get_number_of_elements
__get_number_of_elements__(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → int
## ElementService.get_number_of_leaf_elements
__get_number_of_leaf_elements__(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → int
## ElementService.get_number_of_numeric_elements
__get_number_of_numeric_elements__(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → int
## ElementService.get_number_of_string_elements
__get_number_of_string_elements__(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → int
## ElementService.get_numeric_element_names
__get_numeric_element_names__(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → List[str]
## ElementService.get_numeric_elements
__get_numeric_elements__(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → List[TM1py.Objects.Element.Element]
## ElementService.get_parents
__get_parents__(`dimension_name: str`, `hierarchy_name: str`, `element_name: str`, `**kwargs`) → List[str]
## ElementService.get_parents_of_all_elements
__get_parents_of_all_elements__(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → Dict[str, List[str]]
## ElementService.get_process_service
__get_process_service__()
## ElementService.get_string_element_names
__get_string_element_names__(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → List[str]
## ElementService.get_string_elements
__get_string_elements__(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → List[TM1py.Objects.Element.Element]
## ElementService.hierarchy_exists
__hierarchy_exists__(`dimension_name`, `hierarchy_name`)
## ElementService.remove_edge
__remove_edge__(`dimension_name: str`, `hierarchy_name: str`, `parent: str`, `component: str`, `**kwargs`) → requests.models.Response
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
__update__(`dimension_name: str`, `hierarchy_name: str`, `element: TM1py.Objects.Element.Element`, `**kwargs`) → requests.models.Response

## GitService
<em class="property">class `<code class="descclassname">TM1py.</code>__GitService__(`rest: TM1py.Services.RestService.RestService`)
**Service to interact with GIT**
<dl class="attribute">
## GitService.COMMON_PARAMETERS
__COMMON_PARAMETERS__<em class="property"> = {'author': 'Author', 'branch': 'Branch', 'config': 'Config', 'email': 'Email', 'force': 'Force', 'message': 'Message', 'new_branch': 'NewBranch', 'passphrase': 'Passphrase', 'password': 'Password', 'private_key': 'PrivateKey', 'public_key': 'PublicKey', 'username': 'Username'}`
## GitService.git_execute_plan
__git_execute_plan__(`plan_id: str`, `**kwargs`) → requests.models.Response
<dd><p>Executes a plan based on the planid
:param plan_id: GitPlan id</p>

## GitService.git_get_plans
__git_get_plans__(`**kwargs`) → List[TM1py.Objects.GitPlan.GitPlan]
**Gets a list of currently available GIT plans**

## GitService.git_init
__git_init__(`git_url: str`, `deployment: str`, `username: str = None`, `password: str = None`, `public_key: str = None`, `private_key: str = None`, `passphrase: str = None`, `force: bool = None`, `config: dict = None`, `**kwargs`) → TM1py.Objects.Git.Git
<dd><p>Initialize GIT service, returns Git object
:param git_url: file or http(s) path to GIT repository
:param deployment: name of selected deployment group
:param username: GIT username
:param password: GIT password
:param public_key: SSH public key, available from PAA V2.0.9.4
:param private_key: SSH private key, available from PAA V2.0.9.4
:param passphrase: Passphrase for decrypting private key, if set
:param force: reset git context on True
:param config: Dictionary containing git configuration parameters</p>

## GitService.git_pull
__git_pull__(`branch: str`, `force: bool = None`, `execute: bool = None`, `username: str = None`, `password: str = None`, `public_key: str = None`, `private_key: str = None`, `passphrase: str = None`, `**kwargs`) → requests.models.Response
<dd><p>Creates a gitpull plan, returns response
:param branch: The name of source branch
:param force: A flag passed in for evaluating preconditions
:param execute: Executes the plan right away if True
:param username: GIT username
:param password: GIT password
:param public_key: SSH public key, available from PAA V2.0.9.4
:param private_key: SSH private key, available from PAA V2.0.9.4
:param passphrase: Passphrase for decrypting private key, if set</p>

## GitService.git_push
__git_push__(`message: str`, `author: str`, `email: str`, `branch: str = None`, `new_branch: str = None`, `force: bool = False`, `username: str = None`, `password: str = None`, `public_key: str = None`, `private_key: str = None`, `passphrase: str = None`, `execute: bool = None`, `**kwargs`) → requests.models.Response
<dd><p>Creates a gitpush plan, returns response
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
:param execute: Executes the plan right away if True</p>

## GitService.git_status
__git_status__(`username: str = None`, `password: str = None`, `public_key: str = None`, `private_key: str = None`, `passphrase: str = None`, `**kwargs`) → TM1py.Objects.Git.Git
<dd><p>Get GIT status, returns Git object
:param username: GIT username
:param password: GIT password
:param public_key: SSH public key, available from PAA V2.0.9.4
:param private_key: SSH private key, available from PAA V2.0.9.4
:param passphrase: Passphrase for decrypting private key, if set</p>

## GitService.git_uninit
__git_uninit__(`force: bool = False`, `**kwargs`)
**Unitialize GIT service**
## Parameters:
|Parameter|Description|
|---|---|
|`force`|clean up git context when True|

## GitService.tm1project_delete
__tm1project_delete__()
## GitService.tm1project_get
__tm1project_get__() → TM1py.Objects.GitProject.TM1Project
**_summary_**

## GitService.tm1project_put
__tm1project_put__(`tm1_project: TM1py.Objects.GitProject.TM1Project`) → requests.models.Response

## HierarchyService
<em class="property">class `<code class="descclassname">TM1py.</code>__HierarchyService__(`rest: TM1py.Services.RestService.RestService`)
**Service to handle Object Updates for TM1 Hierarchies**
<dl class="attribute">
## HierarchyService.EDGES_WORKAROUND_VERSIONS
__EDGES_WORKAROUND_VERSIONS__<em class="property"> = ('11.0.002', '11.0.003', '11.1.000')`
## HierarchyService.add_edges
__add_edges__(`dimension_name: str, hierarchy_name: str = None, edges: Dict[Tuple[str, str], int] = None, **kwargs`) → requests.models.Response
**Add Edges to hierarchy. Fails if one edge already exists.**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`edges`||
## Returns: 


## HierarchyService.add_element_attributes
__add_element_attributes__(`dimension_name: str, hierarchy_name: str, element_attributes: List[TM1py.Objects.ElementAttribute.ElementAttribute], **kwargs`)
**Add element attributes to hierarchy. Fails if one element attribute already exists.**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`element_attributes`||
## Returns: 


## HierarchyService.add_elements
__add_elements__(`dimension_name: str, hierarchy_name: str, elements: List[TM1py.Objects.Element.Element], **kwargs`)
**Add elements to hierarchy. Fails if one element already exists.**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`elements`||
## Returns: 


## HierarchyService.create
__create__(`hierarchy: TM1py.Objects.Hierarchy.Hierarchy`, `**kwargs`)
**Create a hierarchy in an existing dimension**
## Parameters:
|Parameter|Description|
|---|---|
|`hierarchy`||
## Returns:</th><td class="field-body">
## HierarchyService.delete
__delete__(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → requests.models.Response
## HierarchyService.exists
__exists__(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → bool
<dd>## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
## Returns: 


## HierarchyService.get
__get__(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → TM1py.Objects.Hierarchy.Hierarchy
**get hierarchy**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`|name of the dimension|
|`hierarchy_name`|name of the hierarchy|
## Returns: 


## HierarchyService.get_all_names
__get_all_names__(`dimension_name: str`, `**kwargs`) → List[str]
**get all names of existing Hierarchies in a dimension**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
## Returns:</th><td class="field-body">
## HierarchyService.get_default_member
__get_default_member__(`dimension_name: str`, `hierarchy_name: str = None`, `**kwargs`) → Optional[str]
<dd><p>Get the defined default_member for a Hierarchy.
Will return the element with index 1, if default member is not specified explicitly in }HierarchyProperty Cube</p>
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
## Returns: 
String, name of Member

## HierarchyService.get_hierarchy_summary
__get_hierarchy_summary__(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`) → Dict[str, int]
## HierarchyService.is_balanced
__is_balanced__(`dimension_name: str`, `hierarchy_name: str`, `**kwargs`)
**Check if hierarchy is balanced**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
## Returns: 


## HierarchyService.remove_all_edges
__remove_all_edges__(`dimension_name: str`, `hierarchy_name: str = None`, `**kwargs`) → requests.models.Response
## HierarchyService.remove_edges_under_consolidation
__remove_edges_under_consolidation__(`dimension_name: str`, `hierarchy_name: str`, `consolidation_element: str`, `**kwargs`) → List[requests.models.Response]
<dd>## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`|Name of the dimension|
|`hierarchy_name`|Name of the hierarchy|
|`consolidation_element`|Name of the Consolidated element|
## Returns: 
response

## HierarchyService.update
__update__(`hierarchy: TM1py.Objects.Hierarchy.Hierarchy`, `**kwargs`) → List[requests.models.Response]
<dd><p>update a hierarchy. It’s a two step process: 
1. Update Hierarchy
2. Update Element-Attributes</p>
<p>Function caters for Bug with Edge Creation:
<a class="reference external" href="https://www.ibm.com/developerworks/community/forums/html/topic?id=75f2b99e-6961-4c71-9364-1d5e1e083eff">https://www.ibm.com/developerworks/community/forums/html/topic?id=75f2b99e-6961-4c71-9364-1d5e1e083eff</a></p>
## Parameters:
|Parameter|Description|
|---|---|
|`hierarchy`|instance of TM1py.Hierarchy|
## Returns:</th><td class="field-body">list of responses
## HierarchyService.update_default_member
__update_default_member__(`dimension_name: str`, `hierarchy_name: str = None`, `member_name: str = ''`, `**kwargs`) → requests.models.Response
<dd><p>Update the default member of a hierarchy.
Currently implemented through TI, since TM1 API does not supports default member updates yet.</p>
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`hierarchy_name`||
|`member_name`||
## Returns: 


## HierarchyService.update_element_attributes
__update_element_attributes__(`hierarchy: TM1py.Objects.Hierarchy.Hierarchy`, `**kwargs`)
**Update the elementattributes of a hierarchy**
## Parameters:
|Parameter|Description|
|---|---|
|`hierarchy`|Instance of TM1py.Hierarchy|
## Returns:</th><td class="field-body">
## HierarchyService.update_or_create
__update_or_create__(`hierarchy: TM1py.Objects.Hierarchy.Hierarchy`, `**kwargs`)
**update if exists else create**
## Parameters:
|Parameter|Description|
|---|---|
|`Hierarchy`||
## Returns:</th><td class="field-body">

## MonitoringService
<em class="property">class `<code class="descclassname">TM1py.</code>__MonitoringService__(`rest: TM1py.Services.RestService.RestService`)
**Service to Query and Cancel Threads in TM1**
## MonitoringService.cancel_all_running_threads
__cancel_all_running_threads__(`**kwargs`) → list
## MonitoringService.cancel_thread
__cancel_thread__(`thread_id: int`, `**kwargs`) → requests.models.Response
**Kill a running thread**
## Parameters:
|Parameter|Description|
|---|---|
|`thread_id`||
## Returns:</th><td class="field-body">
## MonitoringService.close_all_sessions
__close_all_sessions__(`**kwargs`) → list
## MonitoringService.close_session
__close_session__(`session_id`, `**kwargs`) → requests.models.Response
## MonitoringService.disconnect_all_users
__disconnect_all_users__(`**kwargs`) → list
## MonitoringService.disconnect_user
__disconnect_user__(`user_name: str`, `**kwargs`) → requests.models.Response
**Disconnect User**
## Parameters:
|Parameter|Description|
|---|---|
|`user_name`||
## Returns:</th><td class="field-body">
## MonitoringService.get_active_session_threads
__get_active_session_threads__(`exclude_idle: bool = True`, `**kwargs`)
## MonitoringService.get_active_threads
__get_active_threads__(`**kwargs`)
**Return a list of non-idle threads from the TM1 Server**
## Returns:</th><td class="field-body">list: TM1 threads as dict
## MonitoringService.get_active_users
__get_active_users__(`**kwargs`) → List[TM1py.Objects.User.User]
**Get the activate users in TM1**
## Returns:</th><td class="field-body">List of TM1py.User instances
## MonitoringService.get_current_user
__get_current_user__(`**kwargs`)
## MonitoringService.get_sessions
__get_sessions__(`include_user: bool = True`, `include_threads: bool = True`, `**kwargs`) → List[T]
## MonitoringService.get_threads
__get_threads__(`**kwargs`) → List[T]
**Return a dict of the currently running threads from the TM1 Server**
## Returns:</th><td class="field-body">dict: the response
## MonitoringService.user_is_active
__user_is_active__(`user_name: str`, `**kwargs`) → bool
**Check if user is currently active in TM1**
## Parameters:
|Parameter|Description|
|---|---|
|`user_name`||
## Returns:</th><td class="field-body">Boolean

## PowerBiService
<em class="property">class `<code class="descclassname">TM1py.</code>__PowerBiService__(`tm1_rest`)
<dd>## PowerBiService.execute_mdx
__execute_mdx__(`mdx`, `**kwargs`) → pandas.core.frame.DataFrame
## PowerBiService.execute_view
__execute_view__(`cube_name`, `view_name`, `private`, `**kwargs`) → pandas.core.frame.DataFrame
## PowerBiService.get_member_properties
__get_member_properties__(`dimension_name: str`, `hierarchy_name: str`, `member_selection: collections.abc.Iterable = None`, `skip_consolidations: bool = True`, `attributes: collections.abc.Iterable = None`, `skip_parents: bool = False`, `level_names=None`, `parent_attribute: str = None`) → pandas.core.frame.DataFrame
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
<em class="property">class `<code class="descclassname">TM1py.</code>__ProcessService__(`rest: TM1py.Services.RestService.RestService`)
**Service to handle Object Updates for TI Processes**
## ProcessService.compile
__compile__(`name: str`, `**kwargs`) → List[T]
**Compile a Process. Return List of Syntax errors.**
## Parameters:
|Parameter|Description|
|---|---|
|`name`||
## Returns:</th><td class="field-body">
## ProcessService.compile_process
__compile_process__(`process: TM1py.Objects.Process.Process`, `**kwargs`) → List[T]
**Compile a Process. Return List of Syntax errors.**
## Parameters:
|Parameter|Description|
|---|---|
|`process`||
## Returns:</th><td class="field-body">
## ProcessService.create
__create__(`process: TM1py.Objects.Process.Process`, `**kwargs`) → requests.models.Response
**Create a new process on TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`process`|Instance of TM1py.Process class|
## Returns:</th><td class="field-body">Response
## ProcessService.debug_add_breakpoint
__debug_add_breakpoint__(`debug_id: str`, `break_point: TM1py.Objects.ProcessDebugBreakpoint.ProcessDebugBreakpoint`, `**kwargs`) → requests.models.Response
## ProcessService.debug_continue
__debug_continue__(`debug_id: str`, `**kwargs`) → Dict[KT, VT]
## ProcessService.debug_get_breakpoints
__debug_get_breakpoints__(`debug_id: str`, `**kwargs`) → List[T]
## ProcessService.debug_get_variable_values
__debug_get_variable_values__(`debug_id: str`, `**kwargs`) → Dict[KT, VT]
## ProcessService.debug_process
__debug_process__(`process_name: str`, `timeout: float = None`, `**kwargs`) → Dict[KT, VT]
## ProcessService.debug_remove_breakpoint
__debug_remove_breakpoint__(`debug_id: str`, `breakpoint_id: int`, `**kwargs`) → requests.models.Response
## ProcessService.debug_step_out
__debug_step_out__(`debug_id: str`, `**kwargs`) → Dict[KT, VT]
**Resumes execution and runs until next breakpoint or current process has finished.**

## ProcessService.debug_step_over
__debug_step_over__(`debug_id: str`, `**kwargs`) → Dict[KT, VT]
## ProcessService.debug_update_breakpoint
__debug_update_breakpoint__(`debug_id: str`, `break_point: TM1py.Objects.ProcessDebugBreakpoint.ProcessDebugBreakpoint`, `**kwargs`) → requests.models.Response
## ProcessService.delete
__delete__(`name: str`, `**kwargs`) → requests.models.Response
**Delete a process in TM1**
## Parameters:
|Parameter|Description|
|---|---|
|`name`||
## Returns:</th><td class="field-body">Response
## ProcessService.evaluate_boolean_ti_expression
__evaluate_boolean_ti_expression__(`formula: str`)
## ProcessService.evaluate_ti_expression
__evaluate_ti_expression__(`formula: str`, `**kwargs`) → str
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
__execute__(`process_name: str`, `parameters: Dict[KT`, `VT] = None`, `timeout: float = None`, `cancel_at_timeout: bool = False`, `**kwargs`) → requests.models.Response
<dd><p>Ask TM1 Server to execute a process. Call with parameter names as keyword arguments:
tm1.processes.execute(“Bedrock.Server.Wait”, pLegalEntity=”UK01”)</p>
## Parameters:
|Parameter|Description|
|---|---|
|`process_name`||
|`parameters`|Deprecated! dictionary, e.g. {“Parameters”: [ { “Name”: “pLegalEntity”, “Value”: “UK01” }] }|
|`timeout`|Number of seconds that the client will wait to receive the first byte.|
|`cancel_at_timeout`|Abort operation in TM1 when timeout is reached|
## Returns: 


## ProcessService.execute_process_with_return
__execute_process_with_return__(`process: TM1py.Objects.Process.Process`, `timeout: float = None`, `cancel_at_timeout: bool = False`, `**kwargs`) → Tuple[bool, str, str]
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
__execute_ti_code__(`lines_prolog: Iterable[str], lines_epilog: Iterable[str] = None, **kwargs`) → requests.models.Response
**Execute lines of code on the TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`lines_prolog`|list - where each element is a valid statement of TI code.|
|`lines_epilog`|list - where each element is a valid statement of TI code.|

## ProcessService.execute_with_return
__execute_with_return__(`process_name: str`, `timeout: float = None`, `cancel_at_timeout: bool = False`, `**kwargs`) → Tuple[bool, str, str]
<dd><p>Ask TM1 Server to execute a process.
pass process parameters as keyword arguments to this function. E.g:</p>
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
__exists__(`name: str`, `**kwargs`) → bool
**Check if Process exists.**
## Parameters:
|Parameter|Description|
|---|---|
|`name`||
## Returns:</th><td class="field-body">
## ProcessService.get
__get__(`name_process: str`, `**kwargs`) → TM1py.Objects.Process.Process
**Get a process from TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`name_process`||
## Returns:</th><td class="field-body">Instance of the TM1py.Process
## ProcessService.get_all
__get_all__(`skip_control_processes: bool = False`, `**kwargs`) → List[TM1py.Objects.Process.Process]
**Get a processes from TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`skip_control_processes`|bool, True to exclude processes that begin with “}” or “{”|
## Returns:</th><td class="field-body">List, instances of the TM1py.Process
## ProcessService.get_all_names
__get_all_names__(`skip_control_processes: bool = False`, `**kwargs`) → List[str]
**Get List with all process names from TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`skip_control_processes`|bool, True to exclude processes that begin with “}” or “{”|
## Returns:</th><td class="field-body">List of Strings
## ProcessService.get_error_log_file_content
__get_error_log_file_content__(`file_name: str`, `**kwargs`) → str
**Get content of error log file (e.g. TM1ProcessError_20180926213819_65708356_979b248b-232e622c6.log)**
## Parameters:
|Parameter|Description|
|---|---|
|`file_name`|name of the error log file in the TM1 log directory|
## Returns:</th><td class="field-body">String, content of the file
## ProcessService.get_last_message_from_processerrorlog
__get_last_message_from_processerrorlog__(`process_name: str`, `**kwargs`) → str
**Get the latest ProcessErrorLog from a process entity**
## Parameters:
|Parameter|Description|
|---|---|
|`process_name`|name of the process|
## Returns:</th><td class="field-body">String - the errorlog, e.g.:  “Error: Data procedure line (9): Invalid key:<p>Dimension Name: “Product”, Element Name (Key): “ProductA””</p>

## ProcessService.get_processerrorlogs
__get_processerrorlogs__(`process_name: str`, `**kwargs`) → List[T]
**Get all ProcessErrorLog entries for a process**
## Parameters:
|Parameter|Description|
|---|---|
|`process_name`|name of the process|
## Returns:</th><td class="field-body">list - Collection of ProcessErrorLogs
## ProcessService.search_string_in_code
__search_string_in_code__(`search_string: str`, `skip_control_processes: bool = False`, `**kwargs`) → List[str]
<dd><p>Ask TM1 Server for list of process names that contain string anywhere in code tabs: Prolog,Metadata,Data,Epilog
will not search DataSource, Parameters, Variables, or Attributes</p>
## Parameters:
|Parameter|Description|
|---|---|
|`search_string`|case insensitive string to search for|
|`skip_control_processes`|bool, True to exclude processes that begin with “}” or “{”|
## Returns: 
List of strings

## ProcessService.search_string_in_name
__search_string_in_name__(`name_startswith: str = None`, `name_contains: Iterable[T_co] = None`, `name_contains_operator: str = 'and'`, `skip_control_processes: bool = False`, `**kwargs`) → List[str]
**Ask TM1 Server for list of process names that contain or start with string**
## Parameters:
|Parameter|Description|
|---|---|
|`name_startswith`|str, process name begins with (case insensitive)|
|`name_contains`|iterable, found anywhere in name (case insensitive)|
|`name_contains_operator`|‘and’ or ‘or’|
|`skip_control_processes`|bool, True to exclude processes that begin with “}” or “{”|

## ProcessService.update
__update__(`process: TM1py.Objects.Process.Process`, `**kwargs`) → requests.models.Response
**Update an existing Process on TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`process`|Instance of TM1py.Process class|
## Returns:</th><td class="field-body">Response
## ProcessService.update_or_create
__update_or_create__(`process: TM1py.Objects.Process.Process`, `**kwargs`) → requests.models.Response
**Update or Create a Process on TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`process`|Instance of TM1py.Process class|
## Returns:</th><td class="field-body">Response

## RestService
<em class="property">class `<code class="descclassname">TM1py.</code>__RestService__(`**kwargs`)
<dd><p>Low level communication with TM1 instance through HTTP.
Allows to execute HTTP Methods</p>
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
<p>Based on requests module</p>
## RestService.DELETE
__DELETE__(`url: str, data: Union[str, bytes], headers: Dict[KT, VT] = None, timeout: float = None, **kwargs`)
<dd><p>Delete request against TM1 instance
:param url:  String, for instance : /api/v1/Dimensions(‘plan_business_unit’)
:param data: the payload
:param headers: custom headers
:param timeout: Number of seconds that the client will wait to receive the first byte.
:return: response object</p>

## RestService.GET
__GET__(`url: str`, `data: Union[str`, `bytes] = ''`, `headers: Dict[KT`, `VT] = None`, `timeout: float = None`, `**kwargs`)
<dd><p>Perform a GET request against TM1 instance
:param url:
:param data: the payload
:param headers: custom headers
:param timeout: Number of seconds that the client will wait to receive the first byte.
:return: response object</p>

<dl class="attribute">
## RestService.HEADERS
__HEADERS__<em class="property"> = {'Accept': 'application/json;odata.metadata=none,text/plain', 'Connection': 'keep-alive', 'Content-Type': 'application/json; odata.streaming=true; charset=utf-8', 'TM1-SessionContext': 'TM1py', 'User-Agent': 'TM1py'}`
## RestService.PATCH
__PATCH__(`url: str, data: Union[str, bytes], headers: Dict[KT, VT] = None, timeout: float = None, **kwargs`)
<dd><p>PATCH request against the TM1 instance
:param url: String, for instance : /api/v1/Dimensions(‘plan_business_unit’)
:param data: the payload
:param headers: custom headers
:param timeout: Number of seconds that the client will wait to receive the first byte.
:return: response object</p>

## RestService.POST
__POST__(`url: str, data: Union[str, bytes], headers: Dict[KT, VT] = None, timeout: float = None, **kwargs`)
<dd><p>POST request against the TM1 instance
:param url:
:param data: the payload
:param headers: custom headers
:param timeout: Number of seconds that the client will wait to receive the first byte.
:return: response object</p>

## RestService.PUT
__PUT__(`url: str, data: Union[str, bytes], headers: Dict[KT, VT] = None, timeout: float = None, **kwargs`)
<dd><p>PUT request against the TM1 instance
:param url: String, for instance : /api/v1/Dimensions(‘plan_business_unit’)
:param data: the payload
:param headers: custom headers
:param timeout: Number of seconds that the client will wait to receive the first byte.
:return: response object</p>

## RestService.add_compact_json_header
__add_compact_json_header__() → str
## RestService.add_http_header
__add_http_header__(`key: str`, `value: str`)
<dl class="staticmethod">
## RestService.b64_decode_password
<em class="property">static `__b64_decode_password__(`encrypted_password: str`) → str
<dd><p>b64 decoding
:param encrypted_password: encrypted password with b64
:return: password in plain text</p>

<dl class="staticmethod">
## RestService.build_response_from_raw_bytes
<em class="property">static `__build_response_from_raw_bytes__(`data: bytes`) → requests.models.Response
## RestService.cancel_async_operation
__cancel_async_operation__(`async_id: str`, `**kwargs`)
## RestService.cancel_running_operation
__cancel_running_operation__()
<dl class="staticmethod">
## RestService.disable_http_warnings
<em class="property">static `__disable_http_warnings__()
## RestService.get_http_header
__get_http_header__(`key: str`) → str
## RestService.get_monitoring_service
__get_monitoring_service__()
<dl class="attribute">
## RestService.is_admin
__is_admin__
## RestService.is_connected
__is_connected__() → bool
<dd><p>Check if Connection to TM1 Server is established.
## Returns:</p>
<blockquote>
<div>Boolean</blockquote>

## RestService.logout
__logout__(`timeout: float = None`, `**kwargs`)
**End TM1 Session and HTTP session**

## RestService.remove_http_header
__remove_http_header__(`key: str`)
## RestService.retrieve_async_response
__retrieve_async_response__(`async_id: str`, `**kwargs`) → requests.models.Response
<dl class="attribute">
## RestService.sandboxing_disabled
__sandboxing_disabled__
<dl class="attribute">
## RestService.session_id
__session_id__
## RestService.set_version
__set_version__()
<dl class="staticmethod">
## RestService.translate_to_boolean
<em class="property">static `__translate_to_boolean__(`value`) → bool
<dd><p>Takes a boolean or string (eg. true, True, FALSE, etc.) value and returns (boolean) True or False
:param value: True, ‘true’, ‘false’ or ‘False’ …
:return:</p>

<dl class="staticmethod">
## RestService.urllib3_response_from_bytes
<em class="property">static `__urllib3_response_from_bytes__(`data: bytes`) → http.client.HTTPResponse
<dl class="staticmethod">
## RestService.verify_response
<em class="property">static `__verify_response__(`response: requests.models.Response`)
<dd><p>check if Status Code is OK
## Parameters
<blockquote>
<div><dl class="docutils">
<dt><cite>response</cite>: String</dt>
<dd>the response that is returned from a method call</dd>
</dl>
</blockquote>
## Exceptions:</th><td class="field-body">TM1pyException, raises TM1pyException when Code is not 200, 204 etc.
<dl class="attribute">
## RestService.version
__version__
<dl class="staticmethod">
## RestService.wait_time_generator
<em class="property">static `__wait_time_generator__(`timeout: int`)

## SandboxService
<em class="property">class `<code class="descclassname">TM1py.</code>__SandboxService__(`rest: TM1py.Services.RestService.RestService`)
**Service to handle sandboxes in TM1**
## SandboxService.create
__create__(`sandbox: TM1py.Objects.Sandbox.Sandbox`, `**kwargs`) → requests.models.Response
**create a new sandbox in TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`sandbox`|Sandbox|
## Returns:</th><td class="field-body">response
## SandboxService.delete
__delete__(`sandbox_name: str`, `**kwargs`) → requests.models.Response
**delete a sandbox in TM1**
## Parameters:
|Parameter|Description|
|---|---|
|`sandbox_name`||
## Returns:</th><td class="field-body">response
## SandboxService.exists
__exists__(`sandbox_name: str`, `**kwargs`) → bool
**check if the sandbox exists in TM1**
## Parameters:
|Parameter|Description|
|---|---|
|`sandbox_name`|String|
## Returns:</th><td class="field-body">bool
## SandboxService.get
__get__(`sandbox_name: str`, `**kwargs`) → TM1py.Objects.Sandbox.Sandbox
**get a sandbox from TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`sandbox_name`|str|
## Returns:</th><td class="field-body">instance of TM1py.Sandbox
## SandboxService.get_all
__get_all__(`**kwargs`) → List[TM1py.Objects.Sandbox.Sandbox]
**get all sandboxes from TM1 Server**
## Returns:</th><td class="field-body">List of TM1py.Sandbox instances
## SandboxService.get_all_names
__get_all_names__(`**kwargs`) → List[str]
**get all sandbox names**
## Parameters:
|Parameter|Description|
|---|---|
|`kwargs`||
## Returns:</th><td class="field-body">
## SandboxService.merge
__merge__(`source_sandbox_name: str`, `target_sandbox_name: str`, `clean_after: bool = False`, `**kwargs`) → requests.models.Response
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
__publish__(`sandbox_name: str`, `**kwargs`) → requests.models.Response
**publish existing sandbox to base**
## Parameters:
|Parameter|Description|
|---|---|
|`sandbox_name`|str|
## Returns:</th><td class="field-body">response
## SandboxService.reset
__reset__(`sandbox_name: str`, `**kwargs`) → requests.models.Response
**reset all changes in specified sandbox**
## Parameters:
|Parameter|Description|
|---|---|
|`sandbox_name`|str|
## Returns:</th><td class="field-body">response
## SandboxService.update
__update__(`sandbox: TM1py.Objects.Sandbox.Sandbox`, `**kwargs`) → requests.models.Response
**update a sandbox in TM1**
## Parameters:
|Parameter|Description|
|---|---|
|`sandbox`||
## Returns:</th><td class="field-body">response

## SecurityService
<em class="property">class `<code class="descclassname">TM1py.</code>__SecurityService__(`rest: TM1py.Services.RestService.RestService`)
**Service to handle Security stuff**
## SecurityService.add_user_to_groups
__add_user_to_groups__(`user_name: str, groups: Iterable[str], **kwargs`) → requests.models.Response
<dd>## Parameters:
|Parameter|Description|
|---|---|
|`user_name`|name of user|
|`groups`|iterable of groups|
## Returns: 
response

## SecurityService.create_group
__create_group__(`group_name: str`, `**kwargs`) → requests.models.Response
**Create a Security group in the TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`group_name`||
## Returns:</th><td class="field-body">
## SecurityService.create_user
__create_user__(`user: TM1py.Objects.User.User`, `**kwargs`) → requests.models.Response
**Create a user on TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`user`|instance of TM1py.User|
## Returns:</th><td class="field-body">response
## SecurityService.delete_group
__delete_group__(`group_name: str`, `**kwargs`) → requests.models.Response
**Delete a group in the TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`group_name`||
## Returns:</th><td class="field-body">
## SecurityService.delete_user
__delete_user__(`user_name: str`, `**kwargs`) → requests.models.Response
**Delete user on TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`user_name`||
## Returns:</th><td class="field-body">response
## SecurityService.determine_actual_group_name
__determine_actual_group_name__(`group_name: str`, `**kwargs`) → str
## SecurityService.determine_actual_user_name
__determine_actual_user_name__(`user_name: str`, `**kwargs`) → str
## SecurityService.get_all_groups
__get_all_groups__(`**kwargs`) → List[str]
**Get all groups from TM1 Server**
## Returns:</th><td class="field-body">List of strings
## SecurityService.get_all_user_names
__get_all_user_names__(`**kwargs`)
**Get all user names from TM1 Server**
## Returns:</th><td class="field-body">List of TM1py.User instances
## SecurityService.get_all_users
__get_all_users__(`**kwargs`)
**Get all users from TM1 Server**
## Returns:</th><td class="field-body">List of TM1py.User instances
## SecurityService.get_current_user
__get_current_user__(`**kwargs`) → TM1py.Objects.User.User
**Get user and group assignments of this session**
## Returns:</th><td class="field-body">instance of TM1py.User
## SecurityService.get_custom_security_groups
__get_custom_security_groups__(`**kwargs`) → List[str]
## SecurityService.get_groups
__get_groups__(`user_name: str`, `**kwargs`) → List[str]
**Get the groups of a user in TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`user_name`||
## Returns:</th><td class="field-body">List of strings
## SecurityService.get_read_only_users
__get_read_only_users__(`**kwargs`) → List[str]
## SecurityService.get_user
__get_user__(`user_name: str`, `**kwargs`) → TM1py.Objects.User.User
**Get user from TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`user_name`||
## Returns:</th><td class="field-body">instance of TM1py.User
## SecurityService.get_user_names_from_group
__get_user_names_from_group__(`group_name: str`, `**kwargs`) → List[str]
**Get all users from group**
## Parameters:
|Parameter|Description|
|---|---|
|`group_name`||
## Returns:</th><td class="field-body">List of strings
## SecurityService.get_users_from_group
__get_users_from_group__(`group_name: str`, `**kwargs`)
**Get all users from group**
## Parameters:
|Parameter|Description|
|---|---|
|`group_name`||
## Returns:</th><td class="field-body">List of TM1py.User instances
## SecurityService.group_exists
__group_exists__(`group_name: str`, `**kwargs`) → bool
## SecurityService.remove_user_from_group
__remove_user_from_group__(`group_name: str`, `user_name: str`, `**kwargs`) → requests.models.Response
**Remove user from group in TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`group_name`||
|`user_name`||
## Returns: 
response

## SecurityService.security_refresh
__security_refresh__(`**kwargs`) → requests.models.Response
## SecurityService.update_user
__update_user__(`user: TM1py.Objects.User.User`, `**kwargs`) → requests.models.Response
**Update user on TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`user`|instance of TM1py.User|
## Returns:</th><td class="field-body">response
## SecurityService.update_user_password
__update_user_password__(`user_name: str`, `password: str`, `**kwargs`) → requests.models.Response
## SecurityService.user_exists
__user_exists__(`user_name: str`, `**kwargs`) → bool

## ServerService
<em class="property">class `<code class="descclassname">TM1py.</code>__ServerService__(`rest: TM1py.Services.RestService.RestService`)
**Service to query common information from the TM1 Server**
## ServerService.activate_audit_log
__activate_audit_log__()
## ServerService.deactivate_audit_log
__deactivate_audit_log__()
## ServerService.execute_audit_log_delta_request
__execute_audit_log_delta_request__(`**kwargs`) → Dict[KT, VT]
## ServerService.execute_message_log_delta_request
__execute_message_log_delta_request__(`**kwargs`) → Dict[KT, VT]
## ServerService.execute_transaction_log_delta_request
__execute_transaction_log_delta_request__(`**kwargs`) → Dict[KT, VT]
## ServerService.get_active_configuration
__get_active_configuration__(`**kwargs`) → Dict[KT, VT]
**Read effective(!) TM1 config settings as dictionary from TM1 Server**
## Returns:</th><td class="field-body">config as dictionary
## ServerService.get_admin_host
__get_admin_host__(`**kwargs`) → str
## ServerService.get_audit_log_entries
__get_audit_log_entries__(`user: str = None`, `object_type: str = None`, `object_name: str = None`, `since: datetime.datetime = None`, `until: datetime.datetime = None`, `top: int = None`, `**kwargs`) → Dict[KT, VT]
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
__get_configuration__(`**kwargs`) → Dict[KT, VT]
## ServerService.get_data_directory
__get_data_directory__(`**kwargs`) → str
## ServerService.get_last_process_message_from_messagelog
__get_last_process_message_from_messagelog__(`process_name: str`, `**kwargs`) → Optional[str]
**Get the latest message log entry for a process**
## Parameters:
|Parameter|Description|
|---|---|
|`process_name`|name of the process|
## Returns:</th><td class="field-body">String - the message, for instance: “Ausführung normal beendet, verstrichene Zeit 0.03  Sekunden”
## ServerService.get_message_log_entries
__get_message_log_entries__(`reverse: bool = True`, `since: datetime.datetime = None`, `until: datetime.datetime = None`, `top: int = None`, `logger: str = None`, `level: str = None`, `msg_contains: collections.abc.Iterable = None`, `msg_contains_operator: str = 'and'`, `**kwargs`) → Dict[KT, VT]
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
__get_product_version__(`**kwargs`) → str
**Ask TM1 Server for its version**
## Returns:</th><td class="field-body">String, the version
## ServerService.get_server_name
__get_server_name__(`**kwargs`) → str
**Ask TM1 Server for its name**
## Returns:</th><td class="field-body">String, the server name
## ServerService.get_static_configuration
__get_static_configuration__(`**kwargs`) → Dict[KT, VT]
**Read TM1 config settings as dictionary from TM1 Server**
## Returns:</th><td class="field-body">config as dictionary
## ServerService.get_transaction_log_entries
__get_transaction_log_entries__(`reverse: bool = True`, `user: str = None`, `cube: str = None`, `since: datetime.datetime = None`, `until: datetime.datetime = None`, `top: int = None`, `**kwargs`) → Dict[KT, VT]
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
__initialize_audit_log_delta_requests__(`filter=None`, `**kwargs`)
## ServerService.initialize_message_log_delta_requests
__initialize_message_log_delta_requests__(`filter=None`, `**kwargs`)
## ServerService.initialize_transaction_log_delta_requests
__initialize_transaction_log_delta_requests__(`filter=None`, `**kwargs`)
## ServerService.save_data
__save_data__(`**kwargs`) → requests.models.Response
## ServerService.start_performance_monitor
__start_performance_monitor__()
## ServerService.stop_performance_monitor
__stop_performance_monitor__()
## ServerService.update_static_configuration
__update_static_configuration__(`configuration: Dict[KT, VT]`) → requests.models.Response
**Update the .cfg file and triggers TM1 to re-read the file.**
## Parameters:
|Parameter|Description|
|---|---|
|`configuration`||
## Returns:</th><td class="field-body">Response
<dl class="staticmethod">
## ServerService.utc_localize_time
<em class="property">static `__utc_localize_time__(`timestamp`)
## ServerService.write_to_message_log
__write_to_message_log__(`level: str`, `message: str`, `**kwargs`) → None
<dd>## Parameters:
|Parameter|Description|
|---|---|
|`level`|string, FATAL, ERROR, WARN, INFO, DEBUG|
|`message`|string|
## Returns: 



## SubsetService
<em class="property">class `<code class="descclassname">TM1py.</code>__SubsetService__(`rest: TM1py.Services.RestService.RestService`)
**Service to handle Object Updates for TM1 Subsets (dynamic and static)**
## SubsetService.create
__create__(`subset: TM1py.Objects.Subset.Subset`, `private: bool = False`, `**kwargs`) → requests.models.Response
**create subset on the TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`subset`|TM1py.Subset, the subset that shall be created|
|`private`|boolean|
## Returns: 
string: the response

## SubsetService.delete
__delete__(`subset_name: str`, `dimension_name: str`, `hierarchy_name: str = None`, `private: bool = False`, `**kwargs`) → requests.models.Response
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
__delete_elements_from_static_subset__(`dimension_name: str`, `hierarchy_name: str`, `subset_name: str`, `private: bool`, `**kwargs`) → requests.models.Response
## SubsetService.exists
__exists__(`subset_name: str`, `dimension_name: str`, `hierarchy_name: str = None`, `private: bool = False`, `**kwargs`) → bool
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
__get__(`subset_name: str`, `dimension_name: str`, `hierarchy_name: str = None`, `private: bool = False`, `**kwargs`) → TM1py.Objects.Subset.Subset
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
__get_all_names__(`dimension_name: str`, `hierarchy_name: str = None`, `private: bool = False`, `**kwargs`) → List[str]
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
__get_element_names__(`dimension_name: str`, `hierarchy_name: str`, `subset_name: str`, `private: bool = False`, `**kwargs`)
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
__make_static__(`subset_name: str`, `dimension_name: str`, `hierarchy_name: str = None`, `private: bool = False`) → requests.models.Response
<dd><p>convert a dynamic subset into static subset on the TM1 Server
:param subset_name: String, name of the subset
:param dimension_name: String, name of the dimension
:param hierarchy_name: String, name of the hierarchy
:param private: Boolean
:return: response</p>

## SubsetService.update
__update__(`subset: TM1py.Objects.Subset.Subset`, `private: bool = False`, `**kwargs`) → requests.models.Response
**update a subset on the TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`subset`|instance of TM1py.Subset.|
|`private`|Boolean|
## Returns: 
response

## SubsetService.update_or_create
__update_or_create__(`subset: TM1py.Objects.Subset.Subset`, `private: bool = False`, `**kwargs`) → requests.models.Response
**update if exists else create**
## Parameters:
|Parameter|Description|
|---|---|
|`subset`||
|`private`||
## Returns: 



## TM1Service
<em class="property">class `<code class="descclassname">TM1py.</code>__TM1Service__(`**kwargs`)
**All features of TM1py are exposed through this service**
<p>Can be saved and restored from File, to avoid multiple authentication with TM1.</p>
<dl class="attribute">
## TM1Service.connection
__connection__
## TM1Service.logout
__logout__(`**kwargs`)
## TM1Service.re_authenticate
__re_authenticate__()
<dl class="classmethod">
## TM1Service.restore_from_file
<em class="property">classmethod `__restore_from_file__(`file_name`)
## TM1Service.save_to_file
__save_to_file__(`file_name`)
<dl class="attribute">
## TM1Service.version
__version__
<dl class="attribute">
## TM1Service.whoami
__whoami__

## ViewService
<em class="property">class `<code class="descclassname">TM1py.</code>__ViewService__(`rest: TM1py.Services.RestService.RestService`)
**Service to handle Object Updates for cube views (NativeViews and MDXViews)**
## ViewService.create
__create__(`view: Union[TM1py.Objects.MDXView.MDXView, TM1py.Objects.NativeView.NativeView], private: bool = False, **kwargs`) → requests.models.Response
**create a new view on TM1 Server**
## Parameters:
|Parameter|Description|
|---|---|
|`view`|instance of subclass of TM1py.View (TM1py.NativeView or TM1py.MDXView)|
|`private`|boolean|
## Returns: 
Response

## ViewService.delete
__delete__(`cube_name: str`, `view_name: str`, `private: bool = False`, `**kwargs`) → requests.models.Response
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
__exists__(`cube_name: str`, `view_name: str`, `private: bool = None`, `**kwargs`)
**Checks if view exists as private, public or both**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`|string, name of the cube|
|`view_name`|string, name of the view|
|`private`|boolean, if None: check for private and public|
<p>:return boolean tuple</p>

## ViewService.get
__get__(`cube_name: str`, `view_name: str`, `private: bool = False`, `**kwargs`) → TM1py.Objects.View.View
## ViewService.get_all
__get_all__(`cube_name: str`, `include_elements: bool = True`, `**kwargs`) → Tuple[List[TM1py.Objects.View.View], List[TM1py.Objects.View.View]]
<dd><p>Get all public and private views from cube.
:param cube_name: String, name of the cube.
:param include_elements: false to return view details without elements, faster
:return: 2 Lists of TM1py.View instances: private views, public views</p>

## ViewService.get_all_names
__get_all_names__(`cube_name: str`, `**kwargs`) → Tuple[List[str], List[str]]
<dd>## Parameters:
|Parameter|Description|
|---|---|
|`cube_name`||
## Returns:</th><td class="field-body">
## ViewService.get_mdx_view
__get_mdx_view__(`cube_name: str`, `view_name: str`, `private: bool = False`, `**kwargs`) → TM1py.Objects.MDXView.MDXView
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
__get_native_view__(`cube_name: str`, `view_name: str`, `private=False`, `**kwargs`) → TM1py.Objects.NativeView.NativeView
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
__search_subset_in_native_views__(`dimension_name: str = None`, `subset_name: str = None`, `cube_name: str = None`, `include_elements: bool = False`, `**kwargs`) → Tuple[List[TM1py.Objects.View.View], List[TM1py.Objects.View.View]]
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
__update__(`view: Union[TM1py.Objects.MDXView.MDXView, TM1py.Objects.NativeView.NativeView], private: bool = False, **kwargs`) → requests.models.Response
**Update an existing view**
## Parameters:
|Parameter|Description|
|---|---|
|`view`|instance of TM1py.NativeView or TM1py.MDXView|
|`private`|boolean|
## Returns: 
response

## ViewService.update_or_create
__update_or_create__(`view: Union[TM1py.Objects.MDXView.MDXView, TM1py.Objects.NativeView.NativeView], private: bool = False, **kwargs`) → requests.models.Response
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
<em class="property">class `<code class="descclassname">TM1py.</code>__Annotation__(`comment_value: str, object_name: str, dimensional_context: Iterable[str], comment_type: str = 'ANNOTATION', annotation_id: str = None, text: str = '', creator: str = None, created: str = None, last_updated_by: str = None, last_updated: str = None`)
**Abtraction of TM1 Annotation**
## Notes:
<li>Class complete, functional and tested.|
<li>doesn’t cover Attachments though|
<dl class="attribute">
## Annotation.body
__body__
<dl class="attribute">
## Annotation.body_as_dict
__body_as_dict__
<dl class="attribute">
## Annotation.comment_value
__comment_value__
## Annotation.construct_body_for_post
__construct_body_for_post__(`cube_dimensions`) → Dict[KT, VT]
<dl class="attribute">
## Annotation.created
__created__
<dl class="attribute">
## Annotation.dimensional_context
__dimensional_context__
<dl class="classmethod">
## Annotation.from_json
<em class="property">classmethod `__from_json__(`annotation_as_json: str`) → TM1py.Objects.Annotation.Annotation
**Alternative constructor**
## Parameters:
|Parameter|Description|
|---|---|
|`annotation_as_json`|String, JSON|
## Returns:</th><td class="field-body">instance of TM1py.Process
<dl class="attribute">
## Annotation.id
__id__
<dl class="attribute">
## Annotation.last_updated
__last_updated__
<dl class="attribute">
## Annotation.last_updated_by
__last_updated_by__
## Annotation.move
__move__(`dimension_order: Iterable[str], dimension: str, target_element: str, source_element: str = None`)
**Move annotation on given dimension from source_element to target_element**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_order`|List, order of the dimensions in the cube|
|`dimension`|dimension name|
|`target_element`|target element name|
|`source_element`|source element name|
## Returns: 


<dl class="attribute">
## Annotation.object_name
__object_name__
<dl class="attribute">
## Annotation.text
__text__

## Application
<em class="property">class `<code class="descclassname">TM1py.</code>__Application__(`path: str, name: str, application_type: Union[TM1py.Objects.Application.ApplicationTypes, str]`)
<dd><dl class="attribute">
## Application.application_id
__application_id__
<dl class="attribute">
## Application.body
__body__
<dl class="attribute">
## Application.body_as_dict
__body_as_dict__

## Chore
<em class="property">class `<code class="descclassname">TM1py.</code>__Chore__(`name: str, start_time: TM1py.Objects.ChoreStartTime.ChoreStartTime, dst_sensitivity: bool, active: bool, execution_mode: str, frequency: TM1py.Objects.ChoreFrequency.ChoreFrequency, tasks: Iterable[TM1py.Objects.ChoreTask.ChoreTask]`)
**Abstraction of TM1 Chore**
<dl class="attribute">
## Chore.MULTIPLE_COMMIT
__MULTIPLE_COMMIT__<em class="property"> = 'MultipleCommit'`
<dl class="attribute">
## Chore.SINGLE_COMMIT
__SINGLE_COMMIT__<em class="property"> = 'SingleCommit'`
## Chore.activate
__activate__()
<dl class="attribute">
## Chore.active
__active__
## Chore.add_task
__add_task__(`task: TM1py.Objects.ChoreTask.ChoreTask`)
<dl class="attribute">
## Chore.body
__body__
<dl class="attribute">
## Chore.body_as_dict
__body_as_dict__
## Chore.construct_body
__construct_body__() → str
<dd><p>construct self.body (json) from the class attributes
:return: String, TM1 JSON representation of a chore</p>

## Chore.deactivate
__deactivate__()
<dl class="attribute">
## Chore.dst_sensitivity
__dst_sensitivity__
<dl class="attribute">
## Chore.execution_mode
__execution_mode__
<dl class="attribute">
## Chore.frequency
__frequency__
<dl class="classmethod">
## Chore.from_dict
<em class="property">classmethod `__from_dict__(`chore_as_dict: Dict[KT, VT]`) → TM1py.Objects.Chore.Chore
**Alternative constructor**
## Parameters:
|Parameter|Description|
|---|---|
|`chore_as_dict`|Chore as dict|
## Returns:</th><td class="field-body">Chore, an instance of this class
<dl class="classmethod">
## Chore.from_json
<em class="property">classmethod `__from_json__(`chore_as_json: str`) → TM1py.Objects.Chore.Chore
**Alternative constructor**
## Parameters:
|Parameter|Description|
|---|---|
|`chore_as_json`|string, JSON. Response of /api/v1/Chores(‘x’)/Tasks?$expand=*|
## Returns:</th><td class="field-body">Chore, an instance of this class
<dl class="attribute">
## Chore.name
__name__
## Chore.reschedule
__reschedule__(`days: int = 0`, `hours: int = 0`, `minutes: int = 0`, `seconds: int = 0`)
<dl class="attribute">
## Chore.start_time
__start_time__
<dl class="attribute">
## Chore.tasks
__tasks__

## ChoreFrequency
<em class="property">class `<code class="descclassname">TM1py.</code>__ChoreFrequency__(`days: Union[str, int], hours: Union[str, int], minutes: Union[str, int], seconds: Union[str, int]`)
**Utility class to handle time representation fore Chore Frequency**
<dl class="attribute">
## ChoreFrequency.days
__days__
<dl class="attribute">
## ChoreFrequency.frequency_string
__frequency_string__
<dl class="classmethod">
## ChoreFrequency.from_string
<em class="property">classmethod `__from_string__(`frequency_string: str`) → TM1py.Objects.ChoreFrequency.ChoreFrequency
<dl class="attribute">
## ChoreFrequency.hours
__hours__
<dl class="attribute">
## ChoreFrequency.minutes
__minutes__
<dl class="attribute">
## ChoreFrequency.seconds
__seconds__

## ChoreStartTime
<em class="property">class `<code class="descclassname">TM1py.</code>__ChoreStartTime__(`year: int`, `month: int`, `day: int`, `hour: int`, `minute: int`, `second: int`, `tz: str = None`)
**Utility class to handle time representation for Chore Start Time**
## ChoreStartTime.add
__add__(`days: int = 0`, `hours: int = 0`, `minutes: int = 0`, `seconds: int = 0`)
<dl class="attribute">
## ChoreStartTime.datetime
__datetime__
<dl class="classmethod">
## ChoreStartTime.from_string
<em class="property">classmethod `__from_string__(`start_time_string: str`) → TM1py.Objects.ChoreStartTime.ChoreStartTime
## ChoreStartTime.set_time
__set_time__(`year: int = None`, `month: int = None`, `day: int = None`, `hour: int = None`, `minute: int = None`, `second: int = None`)
<dl class="attribute">
## ChoreStartTime.start_time_string
__start_time_string__
## ChoreStartTime.subtract
__subtract__(`days: int = 0`, `hours: int = 0`, `minutes: int = 0`, `seconds: int = 0`)

## ChoreTask
<em class="property">class `<code class="descclassname">TM1py.</code>__ChoreTask__(`step: int, process_name: str, parameters: List[Dict[str, str]]`)
**Abstraction of a Chore Task**
<p>A Chore task always conistst of
- The step integer ID: it’s order in the execution plan.</p>
<blockquote>
<div>1 to n, where n is the last Process in the Chore</blockquote>
<ul class="simple">
<li>The name of the process to execute|
<li>The parameters for the process|
<dl class="attribute">
## ChoreTask.body
__body__
<dl class="attribute">
## ChoreTask.body_as_dict
__body_as_dict__
<dl class="classmethod">
## ChoreTask.from_dict
<em class="property">classmethod `__from_dict__(`chore_task_as_dict: Dict[KT, VT]`)
<dl class="attribute">
## ChoreTask.parameters
__parameters__
<dl class="attribute">
## ChoreTask.process_name
__process_name__
<dl class="attribute">
## ChoreTask.step
__step__

## Cube
<em class="property">class `<code class="descclassname">TM1py.</code>__Cube__(`name: str, dimensions: Iterable[str], rules: Union[str, TM1py.Objects.Rules.Rules, None] = None`)
**Abstraction of a TM1 Cube**
<dl class="attribute">
## Cube.body
__body__
<dl class="attribute">
## Cube.dimensions
__dimensions__
<dl class="attribute">
## Cube.feedstrings
__feedstrings__
<dl class="classmethod">
## Cube.from_dict
<em class="property">classmethod `__from_dict__(`cube_as_dict: Dict[KT, VT]`) → TM1py.Objects.Cube.Cube
**Alternative constructor**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_as_dict`|user as dict|
## Returns:</th><td class="field-body">user, an instance of this class
<dl class="classmethod">
## Cube.from_json
<em class="property">classmethod `__from_json__(`cube_as_json: str`) → TM1py.Objects.Cube.Cube
**Alternative constructor**
## Parameters:
|Parameter|Description|
|---|---|
|`cube_as_json`|user as JSON string|
## Returns:</th><td class="field-body">cube, an instance of this class
<dl class="attribute">
## Cube.has_rules
__has_rules__
<dl class="attribute">
## Cube.name
__name__
<dl class="attribute">
## Cube.rules
__rules__
<dl class="attribute">
## Cube.skipcheck
__skipcheck__
<dl class="attribute">
## Cube.undefvals
__undefvals__

## Dimension
<em class="property">class `<code class="descclassname">TM1py.</code>__Dimension__(`name: str`, `hierarchies: Optional[Iterable[TM1py.Objects.Hierarchy.Hierarchy]] = None`)
**Abstraction of TM1 Dimension**
<p>A Dimension is a container for hierarchies.</p>
## Dimension.add_hierarchy
__add_hierarchy__(`hierarchy: TM1py.Objects.Hierarchy.Hierarchy`)
<dl class="attribute">
## Dimension.body
__body__
<dl class="attribute">
## Dimension.body_as_dict
__body_as_dict__
## Dimension.contains_hierarchy
__contains_hierarchy__(`hierarchy_name: str`) → bool
<dl class="attribute">
## Dimension.default_hierarchy
__default_hierarchy__
<dl class="classmethod">
## Dimension.from_dict
<em class="property">classmethod `__from_dict__(`dimension_as_dict: Dict[KT, VT]`) → TM1py.Objects.Dimension.Dimension
<dl class="classmethod">
## Dimension.from_json
<em class="property">classmethod `__from_json__(`dimension_as_json: str`) → TM1py.Objects.Dimension.Dimension
## Dimension.get_hierarchy
__get_hierarchy__(`hierarchy_name: str`) → TM1py.Objects.Hierarchy.Hierarchy
<dl class="attribute">
## Dimension.hierarchies
__hierarchies__
<dl class="attribute">
## Dimension.hierarchy_names
__hierarchy_names__
<dl class="attribute">
## Dimension.name
__name__
## Dimension.remove_hierarchy
__remove_hierarchy__(`hierarchy_name: str`)
<dl class="attribute">
## Dimension.unique_name
__unique_name__

## Element
<em class="property">class `<code class="descclassname">TM1py.</code>__Element__(`name, element_type: Union[TM1py.Objects.Element.Element.Types, str], attributes: List[str] = None, unique_name: str = None, index: int = None`)
**Abstraction of TM1 Element**
<dl class="attribute">
## Element.ELEMENT_ATTRIBUTES_PREFIX
__ELEMENT_ATTRIBUTES_PREFIX__<em class="property"> = '}ElementAttributes_'`
## Element.Types
<em class="property">class `__Types__
**An enumeration.**
<dl class="attribute">
## Element.Types.CONSOLIDATED
__CONSOLIDATED__<em class="property"> = 3`
<dl class="attribute">
## Element.Types.NUMERIC
__NUMERIC__<em class="property"> = 1`
<dl class="attribute">
## Element.Types.STRING
__STRING__<em class="property"> = 2`

<dl class="attribute">
## Element.body
__body__
<dl class="attribute">
## Element.body_as_dict
__body_as_dict__
<dl class="attribute">
## Element.element_attributes
__element_attributes__
<dl class="attribute">
## Element.element_type
__element_type__
<dl class="staticmethod">
## Element.from_dict
<em class="property">static `__from_dict__(`element_as_dict: Dict[KT, VT]`) → TM1py.Objects.Element.Element
<dl class="attribute">
## Element.index
__index__
<dl class="attribute">
## Element.name
__name__
<dl class="attribute">
## Element.unique_name
__unique_name__

## ElementAttribute
<em class="property">class `<code class="descclassname">TM1py.</code>__ElementAttribute__(`name: str, attribute_type: Union[TM1py.Objects.ElementAttribute.ElementAttribute.Types, str]`)
**Abstraction of TM1 Element Attributes**
## ElementAttribute.Types
<em class="property">class `__Types__
**An enumeration.**
<dl class="attribute">
## ElementAttribute.Types.ALIAS
__ALIAS__<em class="property"> = 3`
<dl class="attribute">
## ElementAttribute.Types.NUMERIC
__NUMERIC__<em class="property"> = 1`
<dl class="attribute">
## ElementAttribute.Types.STRING
__STRING__<em class="property"> = 2`

<dl class="attribute">
## ElementAttribute.attribute_type
__attribute_type__
<dl class="attribute">
## ElementAttribute.body
__body__
<dl class="attribute">
## ElementAttribute.body_as_dict
__body_as_dict__
<dl class="classmethod">
## ElementAttribute.from_dict
<em class="property">classmethod `__from_dict__(`element_attribute_as_dict: Dict[KT, VT]`) → TM1py.Objects.ElementAttribute.ElementAttribute
<dl class="classmethod">
## ElementAttribute.from_json
<em class="property">classmethod `__from_json__(`element_attribute_as_json: str`) → TM1py.Objects.ElementAttribute.ElementAttribute
<dl class="attribute">
## ElementAttribute.name
__name__

## Git
<em class="property">class `<code class="descclassname">TM1py.</code>__Git__(`url: str`, `deployment: str`, `force: bool`, `deployed_commit: TM1py.Objects.GitCommit.GitCommit`, `remote: TM1py.Objects.GitRemote.GitRemote`, `config: dict = None`)
**Abstraction of Git object**
<dl class="attribute">
## Git.config
__config__
<dl class="attribute">
## Git.deployed_commit
__deployed_commit__
<dl class="attribute">
## Git.deployment
__deployment__
<dl class="attribute">
## Git.force
__force__
<dl class="classmethod">
## Git.from_dict
<em class="property">classmethod `__from_dict__(`json_response: Dict[KT, VT]`) → TM1py.Objects.Git.Git
<dl class="attribute">
## Git.remote
__remote__
<dl class="attribute">
## Git.url
__url__

## GitCommit
<em class="property">class `<code class="descclassname">TM1py.</code>__GitCommit__(`commit_id: str`, `summary: str`, `author: str`)
**Abstraction of Git Commit**
<dl class="attribute">
## GitCommit.author
__author__
<dl class="attribute">
## GitCommit.commit_id
__commit_id__
<dl class="attribute">
## GitCommit.summary
__summary__

## GitPlan
<em class="property">class `<code class="descclassname">TM1py.</code>__GitPlan__(`plan_id: str`, `branch: str`, `force: bool`)
**Base GitPlan abstraction**
<dl class="attribute">
## GitPlan.branch
__branch__
<dl class="attribute">
## GitPlan.force
__force__
<dl class="attribute">
## GitPlan.plan_id
__plan_id__

## GitRemote
<em class="property">class `<code class="descclassname">TM1py.</code>__GitRemote__(`connected: bool, branches: List[str], tags: List[str]`)
**Abstraction of GitRemote**
<dl class="attribute">
## GitRemote.branches
__branches__
<dl class="attribute">
## GitRemote.connected
__connected__
<dl class="attribute">
## GitRemote.tags
__tags__

## Hierarchy
<em class="property">class `<code class="descclassname">TM1py.</code>__Hierarchy__(`name: str`, `dimension_name: str`, `elements: Optional[Iterable[Element]] = None`, `element_attributes: Optional[Iterable[ElementAttribute]] = None`, `edges: Optional[Dict] = None`, `subsets: Optional[Iterable[str]] = None`, `structure: Optional[int] = None`, `default_member: Optional[str] = None`)
<dd><p>Abstraction of TM1 Hierarchy
Requires reference to a Dimension</p>
<p>Elements modeled as a Dictionary where key is the element name and value an instance of TM1py.Element
{</p>
<blockquote>
<div>‘US’: instance of TM1py.Element,
‘CN’: instance of TM1py.Element,
‘AU’: instance of TM1py.Element</blockquote>
<p>}</p>
<p>ElementAttributes of type TM1py.Objects.ElementAttribute</p>
<p>Edges are represented as a TM1py.Utils.CaseAndSpaceInsensitiveTupleDict: 
{</p>
<blockquote>
<div>(parent1, component1) : 10,
(parent1, component2) : 30</blockquote>
<p>}</p>
<p>Subsets is list of type TM1py.Subset</p>
## Hierarchy.add_component
__add_component__(`parent_name: str`, `component_name: str`, `weight: int`)
## Hierarchy.add_edge
__add_edge__(`parent: str`, `component: str`, `weight: int`)
## Hierarchy.add_element
__add_element__(`element_name: str, element_type: Union[str, TM1py.Objects.Element.Element.Types]`)
## Hierarchy.add_element_attribute
__add_element_attribute__(`name: str`, `attribute_type: str`)
<dl class="attribute">
## Hierarchy.balanced
__balanced__
<dl class="attribute">
## Hierarchy.body
__body__
<dl class="attribute">
## Hierarchy.body_as_dict
__body_as_dict__
## Hierarchy.contains_element
__contains_element__(`element_name: str`) → bool
<dl class="attribute">
## Hierarchy.default_member
__default_member__
<dl class="attribute">
## Hierarchy.dimension_name
__dimension_name__
<dl class="attribute">
## Hierarchy.edges
__edges__
<dl class="attribute">
## Hierarchy.element_attributes
__element_attributes__
<dl class="attribute">
## Hierarchy.elements
__elements__
<dl class="classmethod">
## Hierarchy.from_dict
<em class="property">classmethod `__from_dict__(`hierarchy_as_dict: Dict[KT, VT], dimension_name: str = None`) → TM1py.Objects.Hierarchy.Hierarchy
## Hierarchy.get_ancestors
__get_ancestors__(`element_name: str`, `recursive: bool = False`) → Set[TM1py.Objects.Element.Element]
## Hierarchy.get_descendant_edges
__get_descendant_edges__(`element_name: str`, `recursive: bool = False`) → Dict[KT, VT]
## Hierarchy.get_descendants
__get_descendants__(`element_name: str`, `recursive: bool = False`, `leaves_only=False`) → Set[TM1py.Objects.Element.Element]
## Hierarchy.get_element
__get_element__(`element_name: str`) → TM1py.Objects.Element.Element
<dl class="attribute">
## Hierarchy.name
__name__
## Hierarchy.remove_all_edges
__remove_all_edges__()
## Hierarchy.remove_all_elements
__remove_all_elements__()
## Hierarchy.remove_edge
__remove_edge__(`parent: str`, `component: str`)
## Hierarchy.remove_edges
__remove_edges__(`edges: Iterable[Tuple[str, str]]`)
## Hierarchy.remove_edges_related_to_element
__remove_edges_related_to_element__(`element_name: str`)
## Hierarchy.remove_element
__remove_element__(`element_name: str`)
## Hierarchy.remove_element_attribute
__remove_element_attribute__(`name: str`)
<dl class="attribute">
## Hierarchy.subsets
__subsets__
## Hierarchy.update_edge
__update_edge__(`parent: str`, `component: str`, `weight: int`)
## Hierarchy.update_element
__update_element__(`element_name: str, element_type: Union[str, TM1py.Objects.Element.Element.Types]`)

## MDXView
<em class="property">class `<code class="descclassname">TM1py.</code>__MDXView__(`cube_name: str`, `view_name: str`, `MDX: str`)
**Abstraction on TM1 MDX view**
<p>IMPORTANT. MDXViews can’t be seen through the old TM1 clients (Archict, Perspectives). They do exist though!</p>
<dl class="attribute">
## MDXView.MDX
__MDX__
<dl class="attribute">
## MDXView.body
__body__
## MDXView.construct_body
__construct_body__() → str
<dl class="classmethod">
## MDXView.from_dict
<em class="property">classmethod `__from_dict__(`view_as_dict: Dict[KT, VT], cube_name: str = None`) → TM1py.Objects.MDXView.MDXView
<dl class="classmethod">
## MDXView.from_json
<em class="property">classmethod `__from_json__(`view_as_json: str`, `cube_name: Optional[str] = None`) → TM1py.Objects.MDXView.MDXView
<dl class="attribute">
## MDXView.mdx
__mdx__
## MDXView.substitute_title
__substitute_title__(`dimension: str`, `hierarchy: str`, `element: str`)
**dimension and hierarchy name are space sensitive!**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension`||
|`hierarchy`||
|`element`||
## Returns: 



## NativeView
<em class="property">class `<code class="descclassname">TM1py.</code>__NativeView__(`cube_name: str`, `view_name: str`, `suppress_empty_columns: Optional[bool] = False`, `suppress_empty_rows: Optional[bool] = False`, `format_string: Optional[str] = '0.#########'`, `titles: Optional[Iterable[TM1py.Objects.Axis.ViewTitleSelection]] = None`, `columns: Optional[Iterable[TM1py.Objects.Axis.ViewAxisSelection]] = None`, `rows: Optional[Iterable[TM1py.Objects.Axis.ViewAxisSelection]] = None`)
**Abstraction of TM1 NativeView (classic cube view)**
## Notes:</th><td class="field-body">Complete, functional and tested<dl class="attribute">
## NativeView.MDX
__MDX__
## NativeView.add_column
__add_column__(`dimension_name: str`, `subset: Union[TM1py.Objects.Subset.Subset`, `TM1py.Objects.Subset.AnonymousSubset] = None`)
**Add Dimension or Subset to the column-axis**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`|name of the dimension|
|`subset`|instance of TM1py.Subset. Can be None|
## Returns: 


## NativeView.add_row
__add_row__(`dimension_name: str`, `subset: TM1py.Objects.Subset.Subset = None`)
**Add Dimension or Subset to the row-axis**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
|`subset`|instance of TM1py.Subset. Can be None instead.|
## Returns: 


## NativeView.add_title
__add_title__(`dimension_name: str`, `selection: str`, `subset: Union[TM1py.Objects.Subset.Subset`, `TM1py.Objects.Subset.AnonymousSubset] = None`)
**Add subset and element to the titles-axis**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`|name of the dimension.|
|`selection`|name of an element.|
|`subset`|instance of TM1py.Subset. Can be None instead.|
## Returns: 


<dl class="attribute">
## NativeView.as_MDX
__as_MDX__
<dd><p>Build a valid MDX Query from an Existing cubeview. 
Takes Zero suppression into account. 
Throws an Exception when no elements are place on the columns.
Subsets are referenced in the result-MDX through the TM1SubsetToSet Function</p>
## Returns:</th><td class="field-body">String, the MDX Query
<dl class="attribute">
## NativeView.body
__body__
<dl class="attribute">
## NativeView.columns
__columns__
<dl class="attribute">
## NativeView.format_string
__format_string__
<dl class="classmethod">
## NativeView.from_dict
<em class="property">classmethod `__from_dict__(`view_as_dict: Dict[KT, VT], cube_name: str = None`) → TM1py.Objects.NativeView.NativeView
<dl class="classmethod">
## NativeView.from_json
<em class="property">classmethod `__from_json__(`view_as_json: str`, `cube_name: Optional[str] = None`) → TM1py.Objects.NativeView.NativeView
<dd><p>Alternative constructor
## Parameters:
<div><cite>view_as_json</cite> : string, JSON</blockquote>
## Returns:</th><td class="field-body"><cite>View</cite> : an instance of this class
<dl class="attribute">
## NativeView.mdx
__mdx__
## NativeView.remove_column
__remove_column__(`dimension_name: str`)
**remove dimension from the column axis**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
## Returns:</th><td class="field-body">
## NativeView.remove_row
__remove_row__(`dimension_name: str`)
**remove dimension from the row axis**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`||
## Returns:</th><td class="field-body">
## NativeView.remove_title
__remove_title__(`dimension_name: str`)
**Remove dimension from the titles-axis**
## Parameters:
|Parameter|Description|
|---|---|
|`dimension_name`|name of the dimension.|
## Returns:</th><td class="field-body">
<dl class="attribute">
## NativeView.rows
__rows__
## NativeView.substitute_title
__substitute_title__(`dimension: str`, `element: str`)
<dl class="attribute">
## NativeView.suppress_empty_cells
__suppress_empty_cells__
<dl class="attribute">
## NativeView.suppress_empty_columns
__suppress_empty_columns__
<dl class="attribute">
## NativeView.suppress_empty_rows
__suppress_empty_rows__
<dl class="attribute">
## NativeView.titles
__titles__

## Process
<em class="property">class `<code class="descclassname">TM1py.</code>__Process__(`name: str`, `has_security_access: Optional[bool] = False`, `ui_data: str = 'CubeAction=1511x0cDataAction=1503x0cCubeLogChanges=0x0c'`, `parameters: Iterable[T_co] = None`, `variables: Iterable[T_co] = None`, `variables_ui_data: Iterable[T_co] = None`, `prolog_procedure: str = ''`, `metadata_procedure: str = ''`, `data_procedure: str = ''`, `epilog_procedure: str = ''`, `datasource_type: str = 'None'`, `datasource_ascii_decimal_separator: str = '.'`, `datasource_ascii_delimiter_char: str = ';'`, `datasource_ascii_delimiter_type: str = 'Character'`, `datasource_ascii_header_records: int = 1`, `datasource_ascii_quote_character: str = ''`, `datasource_ascii_thousand_separator: str = '`, `'`, `datasource_data_source_name_for_client: str = ''`, `datasource_data_source_name_for_server: str = ''`, `datasource_password: str = ''`, `datasource_user_name: str = ''`, `datasource_query: str = ''`, `datasource_uses_unicode: bool = True`, `datasource_view: str = ''`, `datasource_subset: str = ''`)
**Abstraction of a TM1 Process.**
<p>IMPORTANT. doesn’t work with Processes that were generated through the Wizard</p>
<dl class="attribute">
## Process.AUTO_GENERATED_STATEMENTS
__AUTO_GENERATED_STATEMENTS__<em class="property"> = '#****Begin: Generated Statements***\r\n#****End: Generated Statements****\r\n'`
<dl class="attribute">
## Process.BEGIN_GENERATED_STATEMENTS
__BEGIN_GENERATED_STATEMENTS__<em class="property"> = '#****Begin: Generated Statements***'`
<dl class="attribute">
## Process.END_GENERATED_STATEMENTS
__END_GENERATED_STATEMENTS__<em class="property"> = '#****End: Generated Statements****'`
<dl class="attribute">
## Process.MAX_STATEMENTS
__MAX_STATEMENTS__<em class="property"> = 16380`
<dl class="staticmethod">
## Process.add_generated_string_to_code
<em class="property">static `__add_generated_string_to_code__(`code: str`) → str
## Process.add_parameter
__add_parameter__(`name: str, prompt: str, value: Union[str, int, float], parameter_type: Optional[str] = None`)
<dd>## Parameters:
|Parameter|Description|
|---|---|
|`name`||
|`prompt`||
|`value`||
|`parameter_type`|introduced in TM1 11 REST API, therefor optional. if Not given type is derived from value|
## Returns: 


## Process.add_variable
__add_variable__(`name: str`, `variable_type: str`)
**add variable to the process**
## Parameters:
|Parameter|Description|
|---|---|
|`name`|<ul>
<li>|
|
|`variable_type`|‘String’ or ‘Numeric’|
## Returns: 


<dl class="attribute">
## Process.body
__body__
<dl class="attribute">
## Process.data_procedure
__data_procedure__
<dl class="attribute">
## Process.datasource_ascii_decimal_separator
__datasource_ascii_decimal_separator__
<dl class="attribute">
## Process.datasource_ascii_delimiter_char
__datasource_ascii_delimiter_char__
<dl class="attribute">
## Process.datasource_ascii_delimiter_type
__datasource_ascii_delimiter_type__
<dl class="attribute">
## Process.datasource_ascii_header_records
__datasource_ascii_header_records__
<dl class="attribute">
## Process.datasource_ascii_quote_character
__datasource_ascii_quote_character__
<dl class="attribute">
## Process.datasource_ascii_thousand_separator
__datasource_ascii_thousand_separator__
<dl class="attribute">
## Process.datasource_data_source_name_for_client
__datasource_data_source_name_for_client__
<dl class="attribute">
## Process.datasource_data_source_name_for_server
__datasource_data_source_name_for_server__
<dl class="attribute">
## Process.datasource_password
__datasource_password__
<dl class="attribute">
## Process.datasource_query
__datasource_query__
<dl class="attribute">
## Process.datasource_subset
__datasource_subset__
<dl class="attribute">
## Process.datasource_type
__datasource_type__
<dl class="attribute">
## Process.datasource_user_name
__datasource_user_name__
<dl class="attribute">
## Process.datasource_uses_unicode
__datasource_uses_unicode__
<dl class="attribute">
## Process.datasource_view
__datasource_view__
## Process.drop_parameter_types
__drop_parameter_types__()
<dl class="attribute">
## Process.epilog_procedure
__epilog_procedure__
<dl class="classmethod">
## Process.from_dict
<em class="property">classmethod `__from_dict__(`process_as_dict: Dict[KT, VT]`) → TM1py.Objects.Process.Process
<dd>## Parameters:
|Parameter|Description|
|---|---|
|`process_as_dict`|Dictionary, process as dictionary|
## Returns:</th><td class="field-body">an instance of this class
<dl class="classmethod">
## Process.from_json
<em class="property">classmethod `__from_json__(`process_as_json: str`) → TM1py.Objects.Process.Process
<dd>## Parameters:
|Parameter|Description|
|---|---|
|`process_as_json`|response of /api/v1/Processes(‘x’)?$expand=*|
## Returns:</th><td class="field-body">an instance of this class
<dl class="attribute">
## Process.has_security_access
__has_security_access__
<dl class="attribute">
## Process.metadata_procedure
__metadata_procedure__
<dl class="attribute">
## Process.name
__name__
<dl class="attribute">
## Process.parameters
__parameters__
<dl class="attribute">
## Process.prolog_procedure
__prolog_procedure__
## Process.remove_parameter
__remove_parameter__(`name: str`)
## Process.remove_variable
__remove_variable__(`name: str`)
<dl class="attribute">
## Process.variables
__variables__

## Rules
<em class="property">class `<code class="descclassname">TM1py.</code>__Rules__(`rules: str`)
**Abstraction of Rules on a cube.**
<dl class="docutils">
<dt>rules_analytics</dt>
<dd>A collection of rulestatements, where each statement is stored in uppercase without linebreaks.
comments are not included.</dd>
</dl>
<dl class="attribute">
## Rules.KEYWORDS
__KEYWORDS__<em class="property"> = ['SKIPCHECK', 'FEEDSTRINGS', 'UNDEFVALS', 'FEEDERS']`
<dl class="attribute">
## Rules.feeder_statements
__feeder_statements__
<dl class="attribute">
## Rules.feedstrings
__feedstrings__
<dl class="attribute">
## Rules.has_feeders
__has_feeders__
## Rules.init_analytics
__init_analytics__()
<dl class="attribute">
## Rules.rule_statements
__rule_statements__
<dl class="attribute">
## Rules.rules_analytics
__rules_analytics__
<dl class="attribute">
## Rules.skipcheck
__skipcheck__
<dl class="attribute">
## Rules.text
__text__
<dl class="attribute">
## Rules.undefvals
__undefvals__

## Sandbox
<em class="property">class `<code class="descclassname">TM1py.</code>__Sandbox__(`name: str`, `include_in_sandbox_dimension: bool = True`)
**Abstraction of a TM1 Sandbox**
<dl class="attribute">
## Sandbox.body
__body__
<dl class="classmethod">
## Sandbox.from_dict
<em class="property">classmethod `__from_dict__(`sandbox_as_dict: Dict[KT, VT]`) → TM1py.Objects.Sandbox.Sandbox
**Alternative constructor**
## Parameters:
|Parameter|Description|
|---|---|
|`sandbox_as_dict`|user as dict|
## Returns:</th><td class="field-body">an instance of this class
<dl class="classmethod">
## Sandbox.from_json
<em class="property">classmethod `__from_json__(`sandbox_as_json: str`) → TM1py.Objects.Sandbox.Sandbox
**Alternative constructor**
## Parameters:
|Parameter|Description|
|---|---|
|`sandbox_as_json`|user as JSON string|
## Returns:</th><td class="field-body">sandbox, an instance of this class
<dl class="attribute">
## Sandbox.include_in_sandbox_dimension
__include_in_sandbox_dimension__
<dl class="attribute">
## Sandbox.name
__name__

## Server
<em class="property">class `<code class="descclassname">TM1py.</code>__Server__(`server_as_dict: Dict[KT, VT]`)
**Abstraction of the TM1 Server**
## Notes:</th><td class="field-body">contains the information you get from <a class="reference external" href="http://localhost:5895/api/v1/Servers">http://localhost:5895/api/v1/Servers</a>
no methods so far
## Subset
<em class="property">class `<code class="descclassname">TM1py.</code>__Subset__(`subset_name: str`, `dimension_name: str`, `hierarchy_name: str = None`, `alias: str = None`, `expression: str = None`, `elements: Iterable[str] = None`)
**Abstraction of the TM1 Subset (dynamic and static)**
## Subset.add_elements
__add_elements__(`elements: Iterable[str]`)
<dd><p>add Elements to static subsets
## Parameters:
<div><cite>elements</cite> : list of element names</blockquote>

<dl class="attribute">
## Subset.alias
__alias__
<dl class="attribute">
## Subset.body
__body__
**same logic here as in TM1 : when subset has expression its dynamic, otherwise static**

<dl class="attribute">
## Subset.body_as_dict
__body_as_dict__
**same logic here as in TM1 : when subset has expression its dynamic, otherwise static**

<dl class="attribute">
## Subset.dimension_name
__dimension_name__
<dl class="attribute">
## Subset.elements
__elements__
<dl class="attribute">
## Subset.expression
__expression__
<dl class="classmethod">
## Subset.from_dict
<em class="property">classmethod `__from_dict__(`subset_as_dict: Dict[KT, VT]`) → TM1py.Objects.Subset.Subset
<dl class="classmethod">
## Subset.from_json
<em class="property">classmethod `__from_json__(`subset_as_json: str`) → TM1py.Objects.Subset.Subset
<dd><p>Alternative constructor
## Parameters:
<div><dl class="docutils">
<dt><cite>subset_as_json</cite> <span class="classifier-delimiter">: <span class="classifier">string, JSON</dt>
<dd>representation of Subset as specified in CSDL</dd>
</dl>
</blockquote>
## Returns:</th><td class="field-body"><cite>Subset</cite> : an instance of this class
<dl class="attribute">
## Subset.hierarchy_name
__hierarchy_name__
<dl class="attribute">
## Subset.is_dynamic
__is_dynamic__
<dl class="attribute">
## Subset.is_static
__is_static__
<dl class="attribute">
## Subset.name
__name__
<dl class="attribute">
## Subset.type
__type__

## User
<em class="property">class `<code class="descclassname">TM1py.</code>__User__(`name: str, groups: Iterable[str], friendly_name: Optional[str] = None, password: Optional[str] = None, user_type: Union[TM1py.Objects.User.UserType, str] = None, enabled: bool = None`)
**Abstraction of a TM1 User**
## User.add_group
__add_group__(`group_name: str`)
<dl class="attribute">
## User.body
__body__
## User.construct_body
__construct_body__() → str
<dd><p>construct body (json) from the class attributes
:return: String, TM1 JSON representation of a user</p>

<dl class="attribute">
## User.enabled
__enabled__
<dl class="attribute">
## User.friendly_name
__friendly_name__
<dl class="classmethod">
## User.from_dict
<em class="property">classmethod `__from_dict__(`user_as_dict: Dict[KT, VT]`) → TM1py.Objects.User.User
**Alternative constructor**
## Parameters:
|Parameter|Description|
|---|---|
|`user_as_dict`|user as dict|
## Returns:</th><td class="field-body">user, an instance of this class
<dl class="classmethod">
## User.from_json
<em class="property">classmethod `__from_json__(`user_as_json: str`)
**Alternative constructor**
## Parameters:
|Parameter|Description|
|---|---|
|`user_as_json`|user as JSON string|
## Returns:</th><td class="field-body">user, an instance of this class
<dl class="attribute">
## User.groups
__groups__
<dl class="attribute">
## User.is_admin
__is_admin__
<dl class="attribute">
## User.name
__name__
<dl class="attribute">
## User.password
__password__
## User.remove_group
__remove_group__(`group_name: str`)
<dl class="attribute">
## User.user_type
__user_type__

## View
<em class="property">class `<code class="descclassname">TM1py.</code>__View__(`cube: str`, `name: str`)
<dd><p>Abstraction of TM1 View
serves as a parentclass for TM1py.Objects.MDXView and TM1py.Objects.NativeView</p>
## View.body
__body__() → str
<dl class="attribute">
## View.cube
__cube__
<dl class="attribute">
## View.mdx
__mdx__
<dl class="attribute">
## View.name
__name__

## ViewAxisSelection
<em class="property">class `<code class="descclassname">TM1py.</code>__ViewAxisSelection__(`dimension_name: str, subset: Union[TM1py.Objects.Subset.Subset, TM1py.Objects.Subset.AnonymousSubset]`)
**Describes what is selected in a dimension on an axis. Can be a Registered Subset or an Anonymous Subset**
<dl class="attribute">
## ViewAxisSelection.body
__body__
<dl class="attribute">
## ViewAxisSelection.body_as_dict
__body_as_dict__
<dl class="attribute">
## ViewAxisSelection.dimension_name
__dimension_name__
<dl class="attribute">
## ViewAxisSelection.hierarchy_name
__hierarchy_name__
<dl class="attribute">
## ViewAxisSelection.subset
__subset__

## ViewTitleSelection
<em class="property">class `<code class="descclassname">TM1py.</code>__ViewTitleSelection__(`dimension_name: str, subset: Union[TM1py.Objects.Subset.AnonymousSubset, TM1py.Objects.Subset.Subset], selected: str`)
<dd><p>Describes what is selected in a dimension on the view title.
Can be a Registered Subset or an Anonymous Subset</p>
<dl class="attribute">
## ViewTitleSelection.body
__body__
<dl class="attribute">
## ViewTitleSelection.dimension_name
__dimension_name__
<dl class="attribute">
## ViewTitleSelection.hierarchy_name
__hierarchy_name__
<dl class="attribute">
## ViewTitleSelection.selected
__selected__
<dl class="attribute">
## ViewTitleSelection.subset
__subset__


<div class="section" id="exceptions">
## Exceptions
## Exceptions.Exceptions.TM1pyTimeout
<em class="property">class `<code class="descclassname">TM1py.Exceptions.Exceptions.</code>__TM1pyTimeout__(`method: str`, `url: str`, `timeout: float`)
## Exceptions.Exceptions.TM1pyVersionException
<em class="property">class `<code class="descclassname">TM1py.Exceptions.Exceptions.</code>__TM1pyVersionException__(`function: str`, `required_version`)
## Exceptions.Exceptions.TM1pyNotAdminException
<em class="property">class `<code class="descclassname">TM1py.Exceptions.Exceptions.</code>__TM1pyNotAdminException__(`function: str`)
## Exceptions.Exceptions.TM1pyRestException
<em class="property">class `<code class="descclassname">TM1py.Exceptions.Exceptions.</code>__TM1pyRestException__(`response: str, status_code: int, reason: str, headers: Mapping[KT, VT_co]`)
**Exception for failing REST operations**
<dl class="attribute">
## Exceptions.Exceptions.TM1pyRestException.headers
__headers__
<dl class="attribute">
## Exceptions.Exceptions.TM1pyRestException.reason
__reason__
<dl class="attribute">
## Exceptions.Exceptions.TM1pyRestException.response
__response__
<dl class="attribute">
## Exceptions.Exceptions.TM1pyRestException.status_code
__status_code__

## Exceptions.Exceptions.TM1pyException
<em class="property">class `<code class="descclassname">TM1py.Exceptions.Exceptions.</code>__TM1pyException__(`message`)
**The default exception for TM1py**

## Exceptions.Exceptions.TM1pyWriteFailureException
<em class="property">class `<code class="descclassname">TM1py.Exceptions.Exceptions.</code>__TM1pyWriteFailureException__(`statuses: List[str], error_log_files: List[str]`)
## Exceptions.Exceptions.TM1pyWritePartialFailureException
<em class="property">class `<code class="descclassname">TM1py.Exceptions.Exceptions.</code>__TM1pyWritePartialFailureException__(`statuses: List[str], error_log_files: List[str], attempts: int`)

