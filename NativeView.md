## NativeView
class TM1py.NativeView(`cube_name: str`, `view_name: str`, `suppress_empty_columns: Optional[bool] = False`, `suppress_empty_rows: Optional[bool] = False`, `format_string: Optional[str] = '0.#########'`, `titles: Optional[Iterable[TM1py.Objects.Axis.ViewTitleSelection]] = None`, `columns: Optional[Iterable[TM1py.Objects.Axis.ViewAxisSelection]] = None`, `rows: Optional[Iterable[TM1py.Objects.Axis.ViewAxisSelection]] = None`)

**Abstraction of TM1 NativeView (classic cube view)**
## Notes:
Complete, functional and tested## NativeView.MDX
MDX

## NativeView.add_column
add_column(`dimension_name: str`, `subset: Union[TM1py.Objects.Subset.Subset`, `TM1py.Objects.Subset.AnonymousSubset] = None`)

**Add Dimension or Subset to the column-axis**
|Parameter|Description|
|---|---|
|`dimension_name`|name of the dimension|
|`subset`|instance of TM1py.Subset. Can be None|

Returns:


## NativeView.add_row
add_row(`dimension_name: str`, `subset: TM1py.Objects.Subset.Subset = None`)

**Add Dimension or Subset to the row-axis**
|Parameter|Description|
|---|---|
|`dimension_name`||
|`subset`|instance of TM1py.Subset. Can be None instead.|

Returns:


## NativeView.add_title
add_title(`dimension_name: str`, `selection: str`, `subset: Union[TM1py.Objects.Subset.Subset`, `TM1py.Objects.Subset.AnonymousSubset] = None`)

**Add subset and element to the titles-axis**
|Parameter|Description|
|---|---|
|`dimension_name`|name of the dimension.|
|`selection`|name of an element.|
|`subset`|instance of TM1py.Subset. Can be None instead.|

Returns:


## NativeView.as_MDX
as_MDX

**Build a valid MDX Query from an Existing cubeview. **
Takes Zero suppression into account.
Throws an Exception when no elements are place on the columns.
Subsets are referenced in the result-MDX through the TM1SubsetToSet Function
Returns: String, the MDX Query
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
view_as_json : string, JSON
Returns: View : an instance of this class
## NativeView.mdx
mdx

## NativeView.remove_column
remove_column(`dimension_name: str`)

**remove dimension from the column axis**
|Parameter|Description|
|---|---|
|`dimension_name`||

Returns:
## NativeView.remove_row
remove_row(`dimension_name: str`)

**remove dimension from the row axis**
|Parameter|Description|
|---|---|
|`dimension_name`||

Returns:
## NativeView.remove_title
remove_title(`dimension_name: str`)

**Remove dimension from the titles-axis**
|Parameter|Description|
|---|---|
|`dimension_name`|name of the dimension.|

Returns:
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


