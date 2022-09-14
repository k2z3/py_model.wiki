## ViewService
class TM1py.ViewService(`rest: TM1py.Services.RestService.RestService`)

**Service to handle Object Updates for cube views (NativeViews and MDXViews)**
## ViewService.create
create(`view: Union[TM1py.Objects.MDXView.MDXView, TM1py.Objects.NativeView.NativeView], private: bool = False, **kwargs`) → requests.models.Response

**create a new view on TM1 Server**
|Parameter|Description|
|---|---|
|`view`|instance of subclass of TM1py.View (TM1py.NativeView or TM1py.MDXView)|
|`private`|boolean|

Returns:  
Response

## ViewService.delete
delete(`cube_name: str`, `view_name: str`, `private: bool = False`, `**kwargs`) → requests.models.Response

**Delete an existing view (MDXView or NativeView) on the TM1 Server**
|Parameter|Description|
|---|---|
|`cube_name`|String, name of the cube|
|`view_name`|String, name of the view|
|`private`|Boolean|

Returns:  
String, the response

## ViewService.exists
exists(`cube_name: str`, `view_name: str`, `private: bool = None`, `**kwargs`)

**Checks if view exists as private, public or both**
|Parameter|Description|
|---|---|
|`cube_name`|string, name of the cube|
|`view_name`|string, name of the view|
|`private`|boolean, if None: check for private and public|

Returns:  
boolean tuple  

## ViewService.get
get(`cube_name: str`, `view_name: str`, `private: bool = False`, `**kwargs`) → TM1py.Objects.View.View

## ViewService.get_all
get_all(`cube_name: str`, `include_elements: bool = True`, `**kwargs`) → Tuple[List[TM1py.Objects.View.View], List[TM1py.Objects.View.View]]

**Get all public and private views from cube.**
|Parameter|Description|
|---|---|
|`cube_name`|String, name of the cube.|
|`include_elements`|false to return view details without elements, faster|

Returns: 2 Lists of TM1py.View instances: private views, public views  

## ViewService.get_all_names
get_all_names(`cube_name: str`, `**kwargs`) → Tuple[List[str], List[str]]

|Parameter|Description|
|---|---|
|`cube_name`||

Returns: 
## ViewService.get_mdx_view
get_mdx_view(`cube_name: str`, `view_name: str`, `private: bool = False`, `**kwargs`) → TM1py.Objects.MDXView.MDXView

**Get an MDXView from TM1 Server**
|Parameter|Description|
|---|---|
|`cube_name`|String, name of the cube|
|`view_name`|String, name of the MDX view|
|`private`|boolean|

Returns:  
instance of TM1py.MDXView

## ViewService.get_native_view
get_native_view(`cube_name: str`, `view_name: str`, `private=False`, `**kwargs`) → TM1py.Objects.NativeView.NativeView

**Get a NativeView from TM1 Server**
|Parameter|Description|
|---|---|
|`cube_name`|string, name of the cube|
|`view_name`|string, name of the native view|
|`private`|boolean|

Returns:  
instance of TM1py.NativeView

## ViewService.search_subset_in_native_views
search_subset_in_native_views(`dimension_name: str = None`, `subset_name: str = None`, `cube_name: str = None`, `include_elements: bool = False`, `**kwargs`) → Tuple[List[TM1py.Objects.View.View], List[TM1py.Objects.View.View]]

**Get all public and private native views that utilize specified dimension subset**
|Parameter|Description|
|---|---|
|`dimension_name`|string, valid dimension name with subset to query|
|`subset_name`|string, valid subset name to search for in views|
|`cube_name`|str, optionally specify cube to search, otherwise will search all cubes|
|`include_elements`|false to return view details without elements, faster|

Returns:  
2 Lists of TM1py.View instances: private views, public views

## ViewService.update
update(`view: Union[TM1py.Objects.MDXView.MDXView, TM1py.Objects.NativeView.NativeView], private: bool = False, **kwargs`) → requests.models.Response

**Update an existing view**
|Parameter|Description|
|---|---|
|`view`|instance of TM1py.NativeView or TM1py.MDXView|
|`private`|boolean|

Returns:  
response

## ViewService.update_or_create
update_or_create(`view: Union[TM1py.Objects.MDXView.MDXView, TM1py.Objects.NativeView.NativeView], private: bool = False, **kwargs`) → requests.models.Response

**update if exists, else create**
|Parameter|Description|
|---|---|
|`view`||
|`private`||
|`kwargs`||

Returns:  

