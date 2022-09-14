## AnnotationService
class TM1py.AnnotationService(`rest: TM1py.Services.RestService.RestService`)

**Service to handle Object Updates for TM1 CellAnnotations**
## AnnotationService.create
create(`annotation: TM1py.Objects.Annotation.Annotation`, `**kwargs`) → requests.models.Response

**create an Annotation**
|Parameter|Description|
|---|---|
|`annotation`|instance of TM1py.Annotation|

## AnnotationService.create_many
create_many(`annotations: Iterable[TM1py.Objects.Annotation.Annotation], **kwargs`) → requests.models.Response

**create an Annotation**
|Parameter|Description|
|---|---|
|`annotations`|instances of TM1py.Annotation|

## AnnotationService.delete
delete(`annotation_id: str`, `**kwargs`) → requests.models.Response

**delete Annotation**
|Parameter|Description|
|---|---|
|`annotation_id`|string, the id of the annotation|

## AnnotationService.get
get(`annotation_id: str`, `**kwargs`) → TM1py.Objects.Annotation.Annotation

**get an annotation from any cube through its unique id**
|Parameter|Description|
|---|---|
|`annotation_id`|String, the id of the annotation|

## AnnotationService.get_all
get_all(`cube_name: str`, `**kwargs`) → List[TM1py.Objects.Annotation.Annotation]

**get all annotations from given cube as a List.**
|Parameter|Description|
|---|---|
|`cube_name`||

## AnnotationService.update
update(`annotation: TM1py.Objects.Annotation.Annotation`, `**kwargs`) → requests.models.Response

**update Annotation.**
updateable attributes: commentValue  
|Parameter|Description|
|---|---|
|`annotation`|instance of TM1py.Annotation|
