## ApplicationService
class TM1py.ApplicationService(`tm1_rest: module 'TM1py.Services.RestService' from '/home/docs/checkouts/readthedocs.org/user_builds/tm1py/checkouts/latest/TM1py/Services/RestService.py'`)

**Service to Read and Write TM1 Applications**
## ApplicationService.create
create(`application: Union[TM1py.Objects.Application.Application, TM1py.Objects.Application.DocumentApplication], private: bool = False, **kwargs`) → requests.models.Response

**Create Planning Analytics application**
|Parameter|Description|
|---|---|
|`application`|instance of Application|
|`private`|boolean|

Returns:  


## ApplicationService.create_document_from_file
create_document_from_file(`path_to_file: str`, `application_path: str`, `application_name: str`, `private: bool = False`, `**kwargs`) → requests.models.Response

**Create DocumentApplication in TM1 from local file**
|Parameter|Description|
|---|---|
|`path_to_file`||
|`application_path`||
|`application_name`||
|`private`||

Returns:  


## ApplicationService.delete
delete(`path: str, application_type: Union[str, TM1py.Objects.Application.ApplicationTypes], application_name: str, private: bool = False, **kwargs`) → requests.models.Response

**Delete Planning Analytics application reference**
|Parameter|Description|
|---|---|
|`path`|path through folder structure to delete the applications entry. For instance: “Finance/Reports”|
|`application_type`|type of the to be deleted application entry|
|`application_name`|name of the to be deleted application entry|
|`private`|Access level of the to be deleted object|

Returns:  


## ApplicationService.exists
exists(`path: str, application_type: Union[str, TM1py.Objects.Application.ApplicationTypes], name: str, private: bool = False, **kwargs`) → bool

**Check if application exists**
|Parameter|Description|
|---|---|
|`path`||
|`application_type`||
|`name`||
|`private`||

Returns:  


## ApplicationService.get
get(`path: str, application_type: Union[str, TM1py.Objects.Application.ApplicationTypes], name: str, private: bool = False, **kwargs`) → TM1py.Objects.Application.Application

**Retrieve Planning Analytics Application**
|Parameter|Description|
|---|---|
|`path`|path with forward slashes|
|`application_type`|str or ApplicationType from Enum|
|`name`||
|`private`||

Returns:  


## ApplicationService.get_document
get_document(`path: str`, `name: str`, `private: bool = False`, `**kwargs`) → TM1py.Objects.Application.DocumentApplication

**Get Excel Application from TM1 Server in binary format. Can be dumped to file.**
|Parameter|Description|
|---|---|
|`path`|path through folder structure to application. For instance: “Finance/P&amp;L.xlsx”|
|`name`|name of the application|
|`private`|boolean|

Returns:  
Return DocumentApplication

## ApplicationService.rename
rename(`path: str, application_type: Union[str, TM1py.Objects.Application.ApplicationTypes], application_name: str, new_application_name: str, private: bool = False, **kwargs`)

## ApplicationService.update
update(`application: Union[TM1py.Objects.Application.Application, TM1py.Objects.Application.DocumentApplication], private: bool = False, **kwargs`) → requests.models.Response

**Update Planning Analytics application**
|Parameter|Description|
|---|---|
|`application`|instance of Application|
|`private`|boolean|

Returns:  


## ApplicationService.update_document_from_file
update_document_from_file(`path_to_file: str`, `application_path: str`, `application_name: str`, `private: bool = False`, `**kwargs`) → requests.models.Response

**Update DocumentApplication in TM1 from local file**
|Parameter|Description|
|---|---|
|`path_to_file`||
|`application_path`||
|`application_name`||
|`private`||

Returns:  


## ApplicationService.update_or_create_document_from_file
update_or_create_document_from_file(`path: str`, `name: str`, `path_to_file: str`, `private: bool = False`, `**kwargs`) → requests.models.Response

**Update or create application from file**
|Parameter|Description|
|---|---|
|`path`|application path on server, i.e. ‘Finance/Reports’|
|`name`|name of the application on server, i.e. ‘Flash.xlsx’|
|`path_to_file`|full local file path of file, i.e. ‘C:UsersUserFlash.xslx’|
|`private`|access level of the object|

Returns:  
Response