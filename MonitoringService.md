## MonitoringService
class TM1py.MonitoringService(`rest: TM1py.Services.RestService.RestService`)

**Service to Query and Cancel Threads in TM1**
## MonitoringService.cancel_all_running_threads
cancel_all_running_threads(`**kwargs`) → list

## MonitoringService.cancel_thread
cancel_thread(`thread_id: int`, `**kwargs`) → requests.models.Response

**Kill a running thread**
|Parameter|Description|
|---|---|
|`thread_id`||

Returns: 
## MonitoringService.close_all_sessions
close_all_sessions(`**kwargs`) → list

## MonitoringService.close_session
close_session(`session_id`, `**kwargs`) → requests.models.Response

## MonitoringService.disconnect_all_users
disconnect_all_users(`**kwargs`) → list

## MonitoringService.disconnect_user
disconnect_user(`user_name: str`, `**kwargs`) → requests.models.Response

**Disconnect User**
|Parameter|Description|
|---|---|
|`user_name`||

Returns: 
## MonitoringService.get_active_session_threads
get_active_session_threads(`exclude_idle: bool = True`, `**kwargs`)

## MonitoringService.get_active_threads
get_active_threads(`**kwargs`)

**Return a list of non-idle threads from the TM1 Server**
Returns: list: TM1 threads as dict
## MonitoringService.get_active_users
get_active_users(`**kwargs`) → List[TM1py.Objects.User.User]

**Get the activate users in TM1**
Returns: List of TM1py.User instances
## MonitoringService.get_current_user
get_current_user(`**kwargs`)

## MonitoringService.get_sessions
get_sessions(`include_user: bool = True`, `include_threads: bool = True`, `**kwargs`) → List[T]

## MonitoringService.get_threads
get_threads(`**kwargs`) → List[T]

**Return a dict of the currently running threads from the TM1 Server**
Returns: dict: the response
## MonitoringService.user_is_active
user_is_active(`user_name: str`, `**kwargs`) → bool

**Check if user is currently active in TM1**
|Parameter|Description|
|---|---|
|`user_name`||

Returns: Boolean