## PowerBiService
class TM1py.PowerBiService(`tm1_rest`)

## PowerBiService.execute_mdx
execute_mdx(`mdx`, `**kwargs`) → pandas.core.frame.DataFrame

## PowerBiService.execute_view
execute_view(`cube_name`, `view_name`, `private`, `**kwargs`) → pandas.core.frame.DataFrame

## PowerBiService.get_member_properties
get_member_properties(`dimension_name: str`, `hierarchy_name: str`, `member_selection: collections.abc.Iterable = None`, `skip_consolidations: bool = True`, `attributes: collections.abc.Iterable = None`, `skip_parents: bool = False`, `level_names=None`, `parent_attribute: str = None`) → pandas.core.frame.DataFrame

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

Returns:  
pandas DataFrame
