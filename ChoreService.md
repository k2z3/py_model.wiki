## ChoreService
class TM1py.ChoreService(`rest: TM1py.Services.RestService.RestService`)

**Service to handle Object Updates for TM1 Chores**
## ChoreService.activate
activate(`chore_name: str`, `**kwargs`) → requests.models.Response

**activate chore on TM1 Server**
|Parameter|Description|
|---|---|
|`chore_name`||
Returns: response  

## ChoreService.create
create(`chore: TM1py.Objects.Chore.Chore`, `**kwargs`) → requests.models.Response

**create a chore**
|Parameter|Description|
|---|---|
|`chore`|instance of TM1py.Chore|

Returns:  

## ChoreService.deactivate
deactivate(`chore_name: str`, `**kwargs`) → requests.models.Response

**deactivate chore on TM1 Server**
|Parameter|Description|
|---|---|
|`chore_name`||
Returns: response  

## ChoreService.delete
delete(`chore_name: str`, `**kwargs`) → requests.models.Response

**delete chore in TM1**
|Parameter|Description|
|---|---|
|`chore_name`||
Returns: response  

## ChoreService.execute_chore
execute_chore(`chore_name: str`, `**kwargs`) → requests.models.Response

**Ask TM1 Server to execute a chore**
|Parameter|Description|
|---|---|
|`chore_name`|String, name of the chore to be executed|

Returns: the response  

## ChoreService.exists
exists(`chore_name: str`, `**kwargs`) → bool

**Check if Chore exists**
|Parameter|Description|
|---|---|
|`chore_name`||

Returns: 
## ChoreService.get
get(`chore_name: str`, `**kwargs`) → TM1py.Objects.Chore.Chore

**Get a chore from the TM1 Server**
|Parameter|Description|
|---|---|
|`chore_name`||
Returns: instance of TM1py.Chore  

## ChoreService.get_all
get_all(`**kwargs`) → List[TM1py.Objects.Chore.Chore]

**get a List of all Chores**
Returns: List of TM1py.Chore  

## ChoreService.get_all_names
get_all_names(`**kwargs`) → List[str]

**get a List of all Chores**
Returns: List of TM1py.Chore  

## ChoreService.search_for_parameter_value
search_for_parameter_value(`parameter_value: str`, `**kwargs`) → List[TM1py.Objects.Chore.Chore]


Return chore details for any/all chores that have a specified value set in the chore parameter settings
*this will NOT check the process parameter default, rather the defined parameter value saved in the chore
|Parameter|Description|
|---|---|
|`parameter_value`|string, will search wildcard for string in parameter value using Contains(string)|

## ChoreService.search_for_process_name
search_for_process_name(`process_name: str`, `**kwargs`) → List[TM1py.Objects.Chore.Chore]

**Return chore details for any/all chores that contain specified process name in tasks**
|Parameter|Description|
|---|---|
|`process_name`|string, a valid ti process name; spaces will be elimniated|

## ChoreService.set_local_start_time
set_local_start_time(`chore_name: str`, `date_time: datetime.datetime`, `**kwargs`) → requests.models.Response

**Makes Server crash if chore is activated (10.2.2 FP6) :)**
|Parameter|Description|
|---|---|
|`chore_name`||
|`date_time`||
Returns:  

## ChoreService.update
update(`chore: TM1py.Objects.Chore.Chore`, `**kwargs`)

**update chore on TM1 Server**
does not update: DST Sensitivity!
|Parameter|Description|
|---|---|
|`chore`||
Returns:  

## ChoreService.update_or_create
update_or_create(`chore: TM1py.Objects.Chore.Chore`, `**kwargs`) → requests.models.Response

## ChoreService.zfill_two
static `zfill_two(`number: int`) → str

**Pad an int with zeros on the left two create two digit string**
|Parameter|Description|
|---|---|
|`number`||

Returns: 
