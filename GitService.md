## GitService
class TM1py.GitService(`rest: TM1py.Services.RestService.RestService`)

**Service to interact with GIT**
## GitService.COMMON_PARAMETERS
COMMON_PARAMETERS = {'author': 'Author', 'branch': 'Branch', 'config': 'Config', 'email': 'Email', 'force': 'Force', 'message': 'Message', 'new_branch': 'NewBranch', 'passphrase': 'Passphrase', 'password': 'Password', 'private_key': 'PrivateKey', 'public_key': 'PublicKey', 'username': 'Username'}

## GitService.git_execute_plan
git_execute_plan(`plan_id: str`, `**kwargs`) → requests.models.Response

**Executes a plan based on the planid**
|Parameter|Description|
|---|---|
|`plan_id`|GitPlan id  |

## GitService.git_get_plans
git_get_plans(`**kwargs`) → List[TM1py.Objects.GitPlan.GitPlan]

**Gets a list of currently available GIT plans**

## GitService.git_init
git_init(`git_url: str`, `deployment: str`, `username: str = None`, `password: str = None`, `public_key: str = None`, `private_key: str = None`, `passphrase: str = None`, `force: bool = None`, `config: dict = None`, `**kwargs`) → TM1py.Objects.Git.Git

**Initialize GIT service, returns Git object**
|Parameter|Description|
|---|---|
|`git_url`|file or http(s) path to GIT repository|
|`deployment`|name of selected deployment group|
|`username`|GIT username|
|`password`|GIT password|
|`public_key`|SSH public key, available from PAA V2.0.9.4|
|`private_key`|SSH private key, available from PAA V2.0.9.4|
|`passphrase`|Passphrase for decrypting private key, if set|
|`force`|reset git context on True|
|`config`|Dictionary containing git configuration parameters  |

## GitService.git_pull
git_pull(`branch: str`, `force: bool = None`, `execute: bool = None`, `username: str = None`, `password: str = None`, `public_key: str = None`, `private_key: str = None`, `passphrase: str = None`, `**kwargs`) → requests.models.Response

**Creates a gitpull plan, returns response**
|Parameter|Description|
|---|---|
|`branch`|The name of source branch|
|`force`|A flag passed in for evaluating preconditions|
|`execute`|Executes the plan right away if True|
|`username`|GIT username|
|`password`|GIT password|
|`public_key`|SSH public key, available from PAA V2.0.9.4|
|`private_key`|SSH private key, available from PAA V2.0.9.4|
|`passphrase`|Passphrase for decrypting private key, if set  |

## GitService.git_push
git_push(`message: str`, `author: str`, `email: str`, `branch: str = None`, `new_branch: str = None`, `force: bool = False`, `username: str = None`, `password: str = None`, `public_key: str = None`, `private_key: str = None`, `passphrase: str = None`, `execute: bool = None`, `**kwargs`) → requests.models.Response

**Creates a gitpush plan, returns response**
|Parameter|Description|
|---|---|
|`message`|Commit message|
|`author`|Name of commit author|
|`email`|Email of commit author|
|`branch`|The branch which last commit will be used as parent commit for new branch.|
Must be empty if GIT repo is empty
|`new_branch`|If specified, creates a new branch and pushes the commit onto it. If not specified,|
pushes to the branch specified in “Branch”
|`force`|A flag passed in for evaluating preconditions|
|`username`|GIT username|
|`password`|GIT password|
|`public_key`|SSH public key, available from PAA V2.0.9.4|
|`private_key`|SSH private key, available from PAA V2.0.9.4|
|`passphrase`|Passphrase for decrypting private key, if set|
|`execute`|Executes the plan right away if True  |

## GitService.git_status
git_status(`username: str = None`, `password: str = None`, `public_key: str = None`, `private_key: str = None`, `passphrase: str = None`, `**kwargs`) → TM1py.Objects.Git.Git

**Get GIT status, returns Git object**
|Parameter|Description|
|---|---|
|`username`|GIT username|
|`password`|GIT password|
|`public_key`|SSH public key, available from PAA V2.0.9.4|
|`private_key`|SSH private key, available from PAA V2.0.9.4|
|`passphrase`|Passphrase for decrypting private key, if set  |

## GitService.git_uninit
git_uninit(`force: bool = False`, `**kwargs`)

**Unitialize GIT service**
|Parameter|Description|
|---|---|
|`force`|clean up git context when True|

## GitService.tm1project_delete
tm1project_delete()

## GitService.tm1project_get
tm1project_get() → TM1py.Objects.GitProject.TM1Project

**_summary_**

## GitService.tm1project_put
tm1project_put(`tm1_project: TM1py.Objects.GitProject.TM1Project`) → requests.models.Response

