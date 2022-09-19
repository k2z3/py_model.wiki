## Chore
class TM1py.Chore(`name: str, start_time: TM1py.Objects.ChoreStartTime.ChoreStartTime, dst_sensitivity: bool, active: bool, execution_mode: str, frequency: TM1py.Objects.ChoreFrequency.ChoreFrequency, tasks: Iterable[TM1py.Objects.ChoreTask.ChoreTask]`)

**Abstraction of TM1 Chore**
## Chore.MULTIPLE_COMMIT
MULTIPLE_COMMIT = 'MultipleCommit'

## Chore.SINGLE_COMMIT
SINGLE_COMMIT = 'SingleCommit'

## Chore.activate
activate()

## Chore.active
active

## Chore.add_task
add_task(`task: TM1py.Objects.ChoreTask.ChoreTask`)

## Chore.body
body

## Chore.body_as_dict
body_as_dict

## Chore.construct_body
construct_body() → str

**construct self.body (json) from the class attributes**
Returns: String, TM1 JSON representation of a chore

## Chore.deactivate
deactivate()

## Chore.dst_sensitivity
dst_sensitivity

## Chore.execution_mode
execution_mode

## Chore.frequency
frequency

## Chore.from_dict
from_dict(`chore_as_dict: Dict[KT, VT]`) → TM1py.Objects.Chore.Chore

**Alternative constructor**
|Parameter|Description|
|---|---|
|`chore_as_dict`|Chore as dict|

Returns: Chore, an instance of this class
## Chore.from_json
from_json(`chore_as_json: str`) → TM1py.Objects.Chore.Chore

**Alternative constructor**
|Parameter|Description|
|---|---|
|`chore_as_json`|string, JSON. Response of /api/v1/Chores(‘x’)/Tasks?$expand=*|

Returns: Chore, an instance of this class

## Chore.name
name

## Chore.reschedule
reschedule(`days: int = 0`, `hours: int = 0`, `minutes: int = 0`, `seconds: int = 0`)

## Chore.start_time
start_time

## Chore.tasks
tasks

