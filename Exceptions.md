## Exceptions
## Exceptions.Exceptions.TM1pyTimeout
class TM1py.Exceptions.Exceptions.TM1pyTimeout(`method: str`, `url: str`, `timeout: float`)

## Exceptions.Exceptions.TM1pyVersionException
class TM1py.Exceptions.Exceptions.TM1pyVersionException(`function: str`, `required_version`)

## Exceptions.Exceptions.TM1pyNotAdminException
class TM1py.Exceptions.Exceptions.TM1pyNotAdminException(`function: str`)

## Exceptions.Exceptions.TM1pyRestException
class TM1py.Exceptions.Exceptions.TM1pyRestException(`response: str, status_code: int, reason: str, headers: Mapping[KT, VT_co]`)

**Exception for failing REST operations**
## Exceptions.Exceptions.TM1pyRestException.headers
headers

## Exceptions.Exceptions.TM1pyRestException.reason
reason

## Exceptions.Exceptions.TM1pyRestException.response
response

## Exceptions.Exceptions.TM1pyRestException.status_code
status_code


## Exceptions.Exceptions.TM1pyException
class TM1py.Exceptions.Exceptions.TM1pyException(`message`)

**The default exception for TM1py**

## Exceptions.Exceptions.TM1pyWriteFailureException
class TM1py.Exceptions.Exceptions.TM1pyWriteFailureException(`statuses: List[str], error_log_files: List[str]`)

## Exceptions.Exceptions.TM1pyWritePartialFailureException
class TM1py.Exceptions.Exceptions.TM1pyWritePartialFailureException(`statuses: List[str], error_log_files: List[str], attempts: int`)
