## ChoreTask
class TM1py.ChoreTask(`step: int, process_name: str, parameters: List[Dict[str, str]]`)

**Abstraction of a Chore Task**
A Chore task always conists of
|Parameter|Description|
|---|---|
|step|integer ID: it’s order in the execution plan. 1 to n, where n is the last Process in the Chore
|process_name|The name of the process to execute|
|parameters|The parameters for the process|

## ChoreTask.body
body

## ChoreTask.body_as_dict
body_as_dict

## ChoreTask.from_dict
from_dict(`chore_task_as_dict: Dict[KT, VT]`)

## ChoreTask.parameters
parameters

## ChoreTask.process_name
process_name

## ChoreTask.step
step


