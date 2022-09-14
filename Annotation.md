## Annotation
class TM1py.Annotation(`comment_value: str, object_name: str, dimensional_context: Iterable[str], comment_type: str = 'ANNOTATION', annotation_id: str = None, text: str = '', creator: str = None, created: str = None, last_updated_by: str = None, last_updated: str = None`)

**Abtraction of TM1 Annotation**

## Notes:
- Class complete, functional and tested.  
- doesn’t cover Attachments though  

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
|Parameter|Description|
|---|---|
|`annotation_as_json`|String, JSON|

Returns: instance of TM1py.Process
## Annotation.id
id

## Annotation.last_updated
last_updated

## Annotation.last_updated_by
last_updated_by

## Annotation.move
move(`dimension_order: Iterable[str], dimension: str, target_element: str, source_element: str = None`)

**Move annotation on given dimension from source_element to target_element**

|Parameter|Description|
|---|---|
|`dimension_order`|List, order of the dimensions in the cube|
|`dimension`|dimension name|
|`target_element`|target element name|
|`source_element`|source element name|

Returns:  

## Annotation.object_name
object_name

## Annotation.text
text
