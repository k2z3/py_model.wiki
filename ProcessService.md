## ProcessService
class TM1py.ProcessService(`rest: TM1py.Services.RestService.RestService`)

**Service to handle Object Updates for TI Processes**
## ProcessService.compile
compile(`name: str`, `**kwargs`) → List[T]

**Compile a Process. Return List of Syntax errors.**
|Parameter|Description|
|---|---|
|`name`||

Returns: 
## ProcessService.compile_process
compile_process(`process: TM1py.Objects.Process.Process`, `**kwargs`) → List[T]

**Compile a Process. Return List of Syntax errors.**
|Parameter|Description|
|---|---|
|`process`||

Returns: 
## ProcessService.create
create(`process: TM1py.Objects.Process.Process`, `**kwargs`) → requests.models.Response

**Create a new process on TM1 Server**
|Parameter|Description|
|---|---|
|`process`|Instance of TM1py.Process class|

Returns: Response
## ProcessService.debug_add_breakpoint
debug_add_breakpoint(`debug_id: str`, `break_point: TM1py.Objects.ProcessDebugBreakpoint.ProcessDebugBreakpoint`, `**kwargs`) → requests.models.Response

## ProcessService.debug_continue
debug_continue(`debug_id: str`, `**kwargs`) → Dict[KT, VT]

## ProcessService.debug_get_breakpoints
debug_get_breakpoints(`debug_id: str`, `**kwargs`) → List[T]

## ProcessService.debug_get_variable_values
debug_get_variable_values(`debug_id: str`, `**kwargs`) → Dict[KT, VT]

## ProcessService.debug_process
debug_process(`process_name: str`, `timeout: float = None`, `**kwargs`) → Dict[KT, VT]

## ProcessService.debug_remove_breakpoint
debug_remove_breakpoint(`debug_id: str`, `breakpoint_id: int`, `**kwargs`) → requests.models.Response

## ProcessService.debug_step_out
debug_step_out(`debug_id: str`, `**kwargs`) → Dict[KT, VT]

**Resumes execution and runs until next breakpoint or current process has finished.**

## ProcessService.debug_step_over
debug_step_over(`debug_id: str`, `**kwargs`) → Dict[KT, VT]

## ProcessService.debug_update_breakpoint
debug_update_breakpoint(`debug_id: str`, `break_point: TM1py.Objects.ProcessDebugBreakpoint.ProcessDebugBreakpoint`, `**kwargs`) → requests.models.Response

## ProcessService.delete
delete(`name: str`, `**kwargs`) → requests.models.Response

**Delete a process in TM1**
|Parameter|Description|
|---|---|
|`name`||

Returns: Response
## ProcessService.evaluate_boolean_ti_expression
evaluate_boolean_ti_expression(`formula: str`)

## ProcessService.evaluate_ti_expression
evaluate_ti_expression(`formula: str`, `**kwargs`) → str


This function is same functionality as hitting “Evaluate” within variable formula editor in TI
Function creates temporary TI and then starts a debug session on that TI
EnableTIDebugging=T must be present in .cfg file
Only suited for Deb and one-off uses, don’t incorporate into dataframe lambda function
|Parameter|Description|
|---|---|
|`formula`|a valid tm1 variable formula (no double quotes, no equals sign, semicolon optional)
Returns: string result from formula

## ProcessService.execute
execute(`process_name: str`, `parameters: Dict[KT`, `VT] = None`, `timeout: float = None`, `cancel_at_timeout: bool = False`, `**kwargs`) → requests.models.Response

**Ask TM1 Server to execute a process. Call with parameter names as keyword arguments:**
tm1.processes.execute(“Bedrock.Server.Wait”, pLegalEntity=”UK01”)  
|Parameter|Description|
|---|---|
|`process_name`||
|`parameters`|Deprecated! dictionary, e.g. {“Parameters”: [ { “Name”: “pLegalEntity”, “Value”: “UK01” }] }|
|`timeout`|Number of seconds that the client will wait to receive the first byte.|
|`cancel_at_timeout`|Abort operation in TM1 when timeout is reached|

Returns:  


## ProcessService.execute_process_with_return
execute_process_with_return(`process: TM1py.Objects.Process.Process`, `timeout: float = None`, `cancel_at_timeout: bool = False`, `**kwargs`) → Tuple[bool, str, str]

**Run unbound TI code directly.**
|Parameter|Description|
|---|---|
|`process`|a TI Process Object|
|`timeout`|Number of seconds that the client will wait to receive the first byte.|
|`cancel_at_timeout`|Abort operation in TM1 when timeout is reached|
|`kwargs`|dictionary of process parameters and values|

Returns:  
success (boolean), status (String), error_log_file (String)

## ProcessService.execute_ti_code
execute_ti_code(`lines_prolog: Iterable[str], lines_epilog: Iterable[str] = None, **kwargs`) → requests.models.Response

**Execute lines of code on the TM1 Server**
|Parameter|Description|
|---|---|
|`lines_prolog`|list - where each element is a valid statement of TI code.|
|`lines_epilog`|list - where each element is a valid statement of TI code.|

## ProcessService.execute_with_return
execute_with_return(`process_name: str`, `timeout: float = None`, `cancel_at_timeout: bool = False`, `**kwargs`) → Tuple[bool, str, str]

**Ask TM1 Server to execute a process.**
pass process parameters as keyword arguments to this function. E.g:  

self.tm1.processes.execute_with_return(
process_name=”Bedrock.Server.Wait”,
pWaitSec=2)
|Parameter|Description|
|---|---|
|`process_name`|name of the TI process|
|`timeout`|Number of seconds that the client will wait to receive the first byte.|
|`cancel_at_timeout`|Abort operation in TM1 when timeout is reached|
|`kwargs`|dictionary of process parameters and values|

Returns:  
success (boolean), status (String), error_log_file (String)

## ProcessService.exists
exists(`name: str`, `**kwargs`) → bool

**Check if Process exists.**
|Parameter|Description|
|---|---|
|`name`||

Returns: 
## ProcessService.get
get(`name_process: str`, `**kwargs`) → TM1py.Objects.Process.Process

**Get a process from TM1 Server**
|Parameter|Description|
|---|---|
|`name_process`||

Returns: Instance of the TM1py.Process
## ProcessService.get_all
get_all(`skip_control_processes: bool = False`, `**kwargs`) → List[TM1py.Objects.Process.Process]

**Get a processes from TM1 Server**
|Parameter|Description|
|---|---|
|`skip_control_processes`|bool, True to exclude processes that begin with “}” or “{”|

Returns: List, instances of the TM1py.Process
## ProcessService.get_all_names
get_all_names(`skip_control_processes: bool = False`, `**kwargs`) → List[str]

**Get List with all process names from TM1 Server**
|Parameter|Description|
|---|---|
|`skip_control_processes`|bool, True to exclude processes that begin with “}” or “{”|

Returns: List of Strings
## ProcessService.get_error_log_file_content
get_error_log_file_content(`file_name: str`, `**kwargs`) → str

**Get content of error log file (e.g. TM1ProcessError_20180926213819_65708356_979b248b-232e622c6.log)**
|Parameter|Description|
|---|---|
|`file_name`|name of the error log file in the TM1 log directory|

Returns: String, content of the file
## ProcessService.get_last_message_from_processerrorlog
get_last_message_from_processerrorlog(`process_name: str`, `**kwargs`) → str

**Get the latest ProcessErrorLog from a process entity**
|Parameter|Description|
|---|---|
|`process_name`|name of the process|

Returns: String - the errorlog, e.g.:  “Error: Data procedure line (9): Invalid key: Dimension Name: “Product”, Element Name (Key): “ProductA””  

## ProcessService.get_processerrorlogs
get_processerrorlogs(`process_name: str`, `**kwargs`) → List[T]

**Get all ProcessErrorLog entries for a process**
|Parameter|Description|
|---|---|
|`process_name`|name of the process|

Returns: list - Collection of ProcessErrorLogs
## ProcessService.search_string_in_code
search_string_in_code(`search_string: str`, `skip_control_processes: bool = False`, `**kwargs`) → List[str]

**Ask TM1 Server for list of process names that contain string anywhere in code tabs: Prolog,Metadata,Data,Epilog**
will not search DataSource, Parameters, Variables, or Attributes  
|Parameter|Description|
|---|---|
|`search_string`|case insensitive string to search for|
|`skip_control_processes`|bool, True to exclude processes that begin with “}” or “{”|

Returns:  
List of strings

## ProcessService.search_string_in_name
search_string_in_name(`name_startswith: str = None`, `name_contains: Iterable[T_co] = None`, `name_contains_operator: str = 'and'`, `skip_control_processes: bool = False`, `**kwargs`) → List[str]

**Ask TM1 Server for list of process names that contain or start with string**
|Parameter|Description|
|---|---|
|`name_startswith`|str, process name begins with (case insensitive)|
|`name_contains`|iterable, found anywhere in name (case insensitive)|
|`name_contains_operator`|‘and’ or ‘or’|
|`skip_control_processes`|bool, True to exclude processes that begin with “}” or “{”|

## ProcessService.update
update(`process: TM1py.Objects.Process.Process`, `**kwargs`) → requests.models.Response

**Update an existing Process on TM1 Server**
|Parameter|Description|
|---|---|
|`process`|Instance of TM1py.Process class|

Returns: Response
## ProcessService.update_or_create
update_or_create(`process: TM1py.Objects.Process.Process`, `**kwargs`) → requests.models.Response

**Update or Create a Process on TM1 Server**
|Parameter|Description|
|---|---|
|`process`|Instance of TM1py.Process class|

Returns: Response
