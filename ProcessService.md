## Process
class TM1py.Process(`name: str`, `has_security_access: Optional[bool] = False`, `ui_data: str = 'CubeAction=1511x0cDataAction=1503x0cCubeLogChanges=0x0c'`, `parameters: Iterable[T_co] = None`, `variables: Iterable[T_co] = None`, `variables_ui_data: Iterable[T_co] = None`, `prolog_procedure: str = ''`, `metadata_procedure: str = ''`, `data_procedure: str = ''`, `epilog_procedure: str = ''`, `datasource_type: str = 'None'`, `datasource_ascii_decimal_separator: str = '.'`, `datasource_ascii_delimiter_char: str = ';'`, `datasource_ascii_delimiter_type: str = 'Character'`, `datasource_ascii_header_records: int = 1`, `datasource_ascii_quote_character: str = ''`, `datasource_ascii_thousand_separator: str = '`, `'`, `datasource_data_source_name_for_client: str = ''`, `datasource_data_source_name_for_server: str = ''`, `datasource_password: str = ''`, `datasource_user_name: str = ''`, `datasource_query: str = ''`, `datasource_uses_unicode: bool = True`, `datasource_view: str = ''`, `datasource_subset: str = ''`)

**Abstraction of a TM1 Process.**
IMPORTANT. doesn’t work with Processes that were generated through the Wizard  
## Process.AUTO_GENERATED_STATEMENTS
AUTO_GENERATED_STATEMENTS = '#****Begin: Generated Statements***\r\n#****End: Generated Statements****\r\n'

## Process.BEGIN_GENERATED_STATEMENTS
BEGIN_GENERATED_STATEMENTS = '#****Begin: Generated Statements***'

## Process.END_GENERATED_STATEMENTS
END_GENERATED_STATEMENTS = '#****End: Generated Statements****'

## Process.MAX_STATEMENTS
MAX_STATEMENTS = 16380

## Process.add_generated_string_to_code
static `add_generated_string_to_code(`code: str`) → str

## Process.add_parameter
add_parameter(`name: str, prompt: str, value: Union[str, int, float], parameter_type: Optional[str] = None`)

|Parameter|Description|
|---|---|
|`name`||
|`prompt`||
|`value`||
|`parameter_type`|introduced in TM1 11 REST API, therefor optional. if Not given type is derived from value|

Returns:  


## Process.add_variable
add_variable(`name: str`, `variable_type: str`)

**add variable to the process**
|Parameter|Description|
|---|---|
|`name`||
|`variable_type`|‘String’ or ‘Numeric’|

Returns:  


## Process.body
body

## Process.data_procedure
data_procedure

## Process.datasource_ascii_decimal_separator
datasource_ascii_decimal_separator

## Process.datasource_ascii_delimiter_char
datasource_ascii_delimiter_char

## Process.datasource_ascii_delimiter_type
datasource_ascii_delimiter_type

## Process.datasource_ascii_header_records
datasource_ascii_header_records

## Process.datasource_ascii_quote_character
datasource_ascii_quote_character

## Process.datasource_ascii_thousand_separator
datasource_ascii_thousand_separator

## Process.datasource_data_source_name_for_client
datasource_data_source_name_for_client

## Process.datasource_data_source_name_for_server
datasource_data_source_name_for_server

## Process.datasource_password
datasource_password

## Process.datasource_query
datasource_query

## Process.datasource_subset
datasource_subset

## Process.datasource_type
datasource_type

## Process.datasource_user_name
datasource_user_name

## Process.datasource_uses_unicode
datasource_uses_unicode

## Process.datasource_view
datasource_view

## Process.drop_parameter_types
drop_parameter_types()

## Process.epilog_procedure
epilog_procedure

## Process.from_dict
from_dict(`process_as_dict: Dict[KT, VT]`) → TM1py.Objects.Process.Process

|Parameter|Description|
|---|---|
|`process_as_dict`|Dictionary, process as dictionary|

Returns: an instance of this class
## Process.from_json
from_json(`process_as_json: str`) → TM1py.Objects.Process.Process

|Parameter|Description|
|---|---|
|`process_as_json`|response of /api/v1/Processes(‘x’)?$expand=*|

Returns: an instance of this class
## Process.has_security_access
has_security_access

## Process.metadata_procedure
metadata_procedure

## Process.name
name

## Process.parameters
parameters

## Process.prolog_procedure
prolog_procedure

## Process.remove_parameter
remove_parameter(`name: str`)

## Process.remove_variable
remove_variable(`name: str`)

## Process.variables
variables
