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
Returns: config as dictionary
## ServerService.get_admin_host
get_admin_host(`**kwargs`) → str

## ServerService.get_audit_log_entries
get_audit_log_entries(`user: str = None`, `object_type: str = None`, `object_name: str = None`, `since: datetime.datetime = None`, `until: datetime.datetime = None`, `top: int = None`, `**kwargs`) → Dict[KT, VT]

|Parameter|Description|
|---|---|
|`user`|UserName|
|`object_type`|ObjectType|
|`object_name`|ObjectName|
|`since`|of type datetime. If it doesn’t have tz information, UTC is assumed.|
|`until`|of type datetime. If it doesn’t have tz information, UTC is assumed.|
|`top`|int|

Returns:  


## ServerService.get_configuration
get_configuration(`**kwargs`) → Dict[KT, VT]

## ServerService.get_data_directory
get_data_directory(`**kwargs`) → str

## ServerService.get_last_process_message_from_messagelog
get_last_process_message_from_messagelog(`process_name: str`, `**kwargs`) → Optional[str]

**Get the latest message log entry for a process**
|Parameter|Description|
|---|---|
|`process_name`|name of the process|

Returns: String - the message, for instance: “Ausführung normal beendet, verstrichene Zeit 0.03  Sekunden”
## ServerService.get_message_log_entries
get_message_log_entries(`reverse: bool = True`, `since: datetime.datetime = None`, `until: datetime.datetime = None`, `top: int = None`, `logger: str = None`, `level: str = None`, `msg_contains: collections.abc.Iterable = None`, `msg_contains_operator: str = 'and'`, `**kwargs`) → Dict[KT, VT]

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

Returns:  
Dict of server log

## ServerService.get_product_version
get_product_version(`**kwargs`) → str

**Ask TM1 Server for its version**
Returns: String, the version
## ServerService.get_server_name
get_server_name(`**kwargs`) → str

**Ask TM1 Server for its name**
Returns: String, the server name
## ServerService.get_static_configuration
get_static_configuration(`**kwargs`) → Dict[KT, VT]

**Read TM1 config settings as dictionary from TM1 Server**
Returns: config as dictionary
## ServerService.get_transaction_log_entries
get_transaction_log_entries(`reverse: bool = True`, `user: str = None`, `cube: str = None`, `since: datetime.datetime = None`, `until: datetime.datetime = None`, `top: int = None`, `**kwargs`) → Dict[KT, VT]

|Parameter|Description|
|---|---|
|`reverse`|Boolean|
|`user`|UserName|
|`cube`|CubeName|
|`since`|of type datetime. If it doesn’t have tz information, UTC is assumed.|
|`until`|of type datetime. If it doesn’t have tz information, UTC is assumed.|
|`top`|int|

Returns:  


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
|Parameter|Description|
|---|---|
|`configuration`||

Returns: Response
## ServerService.utc_localize_time
static `utc_localize_time(`timestamp`)

## ServerService.write_to_message_log
write_to_message_log(`level: str`, `message: str`, `**kwargs`) → None

|Parameter|Description|
|---|---|
|`level`|string, FATAL, ERROR, WARN, INFO, DEBUG|
|`message`|string|

Returns:  