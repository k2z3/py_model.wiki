## RestService
class TM1py.RestService(`**kwargs`)

**Low level communication with TM1 instance through HTTP.**
Allows to execute HTTP Methods  
- GET  
- POST  
- PATCH  
- DELETE  

Takes Care of
- Encodings  
- TM1 User-Login  
- HTTP Headers  
- HTTP Session Management  
- Response Handling  
Based on requests module  

## RestService.DELETE
DELETE(`url: str, data: Union[str, bytes], headers: Dict[KT, VT] = None, timeout: float = None, **kwargs`)

**Delete request against TM1 instance**
|Parameter|Description|
|---|---|
|`url:`|String, for instance `/api/v1/Dimensions(‘plan_business_unit’)`|
|`data`|the payload|
|`headers`|custom headers|
|`timeout`|Number of seconds that the client will wait to receive the first byte.|

Returns: response object  

## RestService.GET
GET(`url: str`, `data: Union[str`, `bytes] = ''`, `headers: Dict[KT`, `VT] = None`, `timeout: float = None`, `**kwargs`)

**Perform a GET request against TM1 instance**
|Parameter|Description|
|---|---|
|`url`||
|`data`|the payload|
|`headers`|custom headers|
|`timeout`|Number of seconds that the client will wait to receive the first byte.|

Returns: response object  

## RestService.HEADERS
HEADERS = {'Accept': 'application/json;odata.metadata=none,text/plain', 'Connection': 'keep-alive', 'Content-Type': 'application/json; odata.streaming=true; charset=utf-8', 'TM1-SessionContext': 'TM1py', 'User-Agent': 'TM1py'}

## RestService.PATCH
PATCH(`url: str, data: Union[str, bytes], headers: Dict[KT, VT] = None, timeout: float = None, **kwargs`)

**PATCH request against the TM1 instance**
|Parameter|Description|
|---|---|
|`url`|String, for instance `|/api/v1/Dimensions(‘plan_business_unit’)`|
|`data`|the payload|
|`headers`|custom headers|
|`timeout`|Number of seconds that the client will wait to receive the first byte.|

Returns: response object  

## RestService.POST
POST(`url: str, data: Union[str, bytes], headers: Dict[KT, VT] = None, timeout: float = None, **kwargs`)

**POST request against the TM1 instance**
|Parameter|Description|
|---|---|
|`url`||
|`data`|the payload|
|`headers`|custom headers|
|`timeout`|Number of seconds that the client will wait to receive the first byte.|

Returns: response object  

## RestService.PUT
PUT(`url: str, data: Union[str, bytes], headers: Dict[KT, VT] = None, timeout: float = None, **kwargs`)

**PUT request against the TM1 instance**
|Parameter|Description|
|---|---|
|`url: String, for instance `|/api/v1/Dimensions(‘plan_business_unit’)|
|`data`|the payload|
|`headers`|custom headers|
|`timeout`|Number of seconds that the client will wait to receive the first byte.|

Returns: response object  

## RestService.add_compact_json_header
add_compact_json_header() → str

## RestService.add_http_header
add_http_header(`key: str`, `value: str`)

## RestService.b64_decode_password
static `b64_decode_password(`encrypted_password: str`) → str

**b64 decoding**
|Parameter|Description|
|---|---|
|`encrypted_password`|encrypted password with b64|

Returns: password in plain text  

## RestService.build_response_from_raw_bytes
static `build_response_from_raw_bytes(`data: bytes`) → requests.models.Response

## RestService.cancel_async_operation
cancel_async_operation(`async_id: str`, `**kwargs`)

## RestService.cancel_running_operation
cancel_running_operation()

## RestService.disable_http_warnings
static disable_http_warnings()

## RestService.get_http_header
get_http_header(`key: str`) → str

## RestService.get_monitoring_service
get_monitoring_service()

## RestService.is_admin
is_admin

## RestService.is_connected
is_connected() → bool

**Check if Connection to TM1 Server is established.**
Returns:   
Boolean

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

## RestService.translate_to_boolean
static `translate_to_boolean(`value`) → bool

**Takes a boolean or string (eg. true, True, FALSE, etc.) value and returns (boolean) True or False**
|Parameter|Description|
|---|---|
|`value`|True, ‘true’, ‘false’ or ‘False’ …|

Returns:  

## RestService.urllib3_response_from_bytes
static `urllib3_response_from_bytes(`data: bytes`) → http.client.HTTPResponse

## RestService.verify_response
static `verify_response(`response: requests.models.Response`)

**check if Status Code is OK**
## Parameters
response: String
the response that is returned from a method call

## Exceptions:
TM1pyException, raises TM1pyException when Code is not 200, 204 etc.
## RestService.version
version

## RestService.wait_time_generator
static `wait_time_generator(`timeout: int`)
