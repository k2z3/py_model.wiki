## MDXView
class TM1py.MDXView(`cube_name: str`, `view_name: str`, `MDX: str`)

**Abstraction on TM1 MDX view**
IMPORTANT. MDXViews can’t be seen through the old TM1 clients (Archict, Perspectives). They do exist though!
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
|Parameter|Description|
|---|---|
|`dimension`||
|`hierarchy`||
|`element`||

Returns:



