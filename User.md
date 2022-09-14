## User
class TM1py.User(`name: str, groups: Iterable[str], friendly_name: Optional[str] = None, password: Optional[str] = None, user_type: Union[TM1py.Objects.User.UserType, str] = None, enabled: bool = None`)

**Abstraction of a TM1 User**
## User.add_group
add_group(`group_name: str`)

## User.body
body

## User.construct_body
construct_body() → str

**construct body (json) from the class attributes**
Returns: String, TM1 JSON representation of a user  

## User.enabled
enabled

## User.friendly_name
friendly_name

## User.from_dict
from_dict(`user_as_dict: Dict[KT, VT]`) → TM1py.Objects.User.User

**Alternative constructor**
|Parameter|Description|
|---|---|
|`user_as_dict`|user as dict|

Returns: user, an instance of this class
## User.from_json
from_json(`user_as_json: str`)

**Alternative constructor**
|Parameter|Description|
|---|---|
|`user_as_json`|user as JSON string|

Returns: user, an instance of this class
## User.groups
groups

## User.is_admin
is_admin

## User.name
name

## User.password
password

## User.remove_group
remove_group(`group_name: str`)

## User.user_type
user_type

