## SecurityService
class TM1py.SecurityService(`rest: TM1py.Services.RestService.RestService`)

**Service to handle Security stuff**
## SecurityService.add_user_to_groups
add_user_to_groups(`user_name: str, groups: Iterable[str], **kwargs`) → requests.models.Response

|Parameter|Description|
|---|---|
|`user_name`|name of user|
|`groups`|iterable of groups|

Returns:  
response

## SecurityService.create_group
create_group(`group_name: str`, `**kwargs`) → requests.models.Response

**Create a Security group in the TM1 Server**
|Parameter|Description|
|---|---|
|`group_name`||

Returns: 
## SecurityService.create_user
create_user(`user: TM1py.Objects.User.User`, `**kwargs`) → requests.models.Response

**Create a user on TM1 Server**
|Parameter|Description|
|---|---|
|`user`|instance of TM1py.User|

Returns: response
## SecurityService.delete_group
delete_group(`group_name: str`, `**kwargs`) → requests.models.Response

**Delete a group in the TM1 Server**
|Parameter|Description|
|---|---|
|`group_name`||

Returns: 
## SecurityService.delete_user
delete_user(`user_name: str`, `**kwargs`) → requests.models.Response

**Delete user on TM1 Server**
|Parameter|Description|
|---|---|
|`user_name`||

Returns: response
## SecurityService.determine_actual_group_name
determine_actual_group_name(`group_name: str`, `**kwargs`) → str

## SecurityService.determine_actual_user_name
determine_actual_user_name(`user_name: str`, `**kwargs`) → str

## SecurityService.get_all_groups
get_all_groups(`**kwargs`) → List[str]

**Get all groups from TM1 Server**
Returns: List of strings
## SecurityService.get_all_user_names
get_all_user_names(`**kwargs`)

**Get all user names from TM1 Server**
Returns: List of TM1py.User instances
## SecurityService.get_all_users
get_all_users(`**kwargs`)

**Get all users from TM1 Server**
Returns: List of TM1py.User instances
## SecurityService.get_current_user
get_current_user(`**kwargs`) → TM1py.Objects.User.User

**Get user and group assignments of this session**
Returns: instance of TM1py.User
## SecurityService.get_custom_security_groups
get_custom_security_groups(`**kwargs`) → List[str]

## SecurityService.get_groups
get_groups(`user_name: str`, `**kwargs`) → List[str]

**Get the groups of a user in TM1 Server**
|Parameter|Description|
|---|---|
|`user_name`||

Returns: List of strings
## SecurityService.get_read_only_users
get_read_only_users(`**kwargs`) → List[str]

## SecurityService.get_user
get_user(`user_name: str`, `**kwargs`) → TM1py.Objects.User.User

**Get user from TM1 Server**
|Parameter|Description|
|---|---|
|`user_name`||

Returns: instance of TM1py.User
## SecurityService.get_user_names_from_group
get_user_names_from_group(`group_name: str`, `**kwargs`) → List[str]

**Get all users from group**
|Parameter|Description|
|---|---|
|`group_name`||

Returns: List of strings
## SecurityService.get_users_from_group
get_users_from_group(`group_name: str`, `**kwargs`)

**Get all users from group**
|Parameter|Description|
|---|---|
|`group_name`||

Returns: List of TM1py.User instances
## SecurityService.group_exists
group_exists(`group_name: str`, `**kwargs`) → bool

## SecurityService.remove_user_from_group
remove_user_from_group(`group_name: str`, `user_name: str`, `**kwargs`) → requests.models.Response

**Remove user from group in TM1 Server**
|Parameter|Description|
|---|---|
|`group_name`||
|`user_name`||

Returns:  
response

## SecurityService.security_refresh
security_refresh(`**kwargs`) → requests.models.Response

## SecurityService.update_user
update_user(`user: TM1py.Objects.User.User`, `**kwargs`) → requests.models.Response

**Update user on TM1 Server**
|Parameter|Description|
|---|---|
|`user`|instance of TM1py.User|

Returns: response
## SecurityService.update_user_password
update_user_password(`user_name: str`, `password: str`, `**kwargs`) → requests.models.Response

## SecurityService.user_exists
user_exists(`user_name: str`, `**kwargs`) → bool

