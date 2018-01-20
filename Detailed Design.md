# 详细设计规约

## 过程流设计

### 对应用例: 获取需求详细信息

![process](images/detailed_design/process_flow_get_detail_requirement.png)

### 对应用例: 更新个人项目经历

![process](images/detailed_design/process_flow_update_experience.png)

### 对应用例: 添加个人项目经历

![process](images/detailed_design/process_flow_add_experience.png)

## 类设计

![class](images/detailed_design/class_design.png)

---
### ProjectController

*com.lab409.crowdingsourcing.controller* 

_public class **ProjectController**_ 

处理与开发项目有关的业务逻辑

#### Fields

| Modifier and Type        | Field          | Description         |
| :----------------------- | :------------- | :------------------ |
| *private ProjectService* | projectService | the project service |
| *private AccountService* | accountService | the account service |

#### Methods

> addProject

* ResJsonTemplate addProject(@RequestParam(value = "project_type") String project_type,	@RequestParam(value = "cost") double cost,	@RequestParam(value = "delivery_cycle") int delivery_cycle,	@RequestParam(value = "warranty_cycle") int warranty_cycle,	@RequestParam(value = "address") String address,	@RequestParam(value = "description") String description,	@RequestParam(value = "project_name") String project_name,	HttpServletRequest request)

Add a project for current user.

**returns**

the project id

**parameters**

- String project_type	：项目类型
- double cost ：项目预算
- int delivery_cycle ： 交付周期
- int warranty_cycle ： 开发周期
- String address：项目地址
- String description：项目描述
- String project_name：项目名称
- HttpServletRequest request：HTTP request

**throws**

GeneralExpection

> searchproject

*public ResJsonTemplate* *searchproject()* 

Get the all the projects.

**returns**

All the projects

**parameters**

none

**throws**

GeneralExpection

> deleteEnrollInfo

*public ResJsonTemplate* *deleteEnrollInfo(String dev_username, Long enroll_project_id)* 

Delete the enroll info of current user.

**returns**

boolean, the result of delete.

**parameters**

- String dev_username : username of the developer
- Long enroll_project_id : project id 

**throws**

GeneralExpection

> getProjectEnrollcount

*public String getProjectEnrollcount(* *Long id)*  

Get the Project Enroll count.

**returns**

the number of this project enroll count

**parameters**

- Long id : project id

**throws**

GeneralExpection

> getEnrolledProjectbyUsername

*public String getEnrolledProjectbyUsername(String username)*

get enrolled project by username

**returns**

a list of projects which is enrolled by target user

**parameters**

- String username: 用户名

**throws**

GeneralExpection

> getDevelopmember

*public String getDevelopmember(Long id)*

Get the Develop members.

**returns**

the List of Develop members

**parameters**

- Long id: project id

**throws**

GeneralExpection

---

### AccountController

*com.lab409.crowdingsourcing.controller* 

_public class **AccountController**_ 

处理与个人信息有关的业务逻辑

#### Fields

| Modifier and Type                     | Field                       | Description                   |
| :------------------------------------ | :-------------------------- | :---------------------------- |
| *public AccountRepository*            | accountRepository           | the DAO of account            |
| *private ProjectExperienceRepository* | projectExperienceRepository | the DAO                       |
| *private AccountService*              | accountService              | service of account            |
| *private UserInfoDetailService*       | userInfoDetailService       | serivce of userInfo           |
| *private DevEnrollInfoRepository*     | devEnrollInfoRepository     | DAO of dev enroll info        |
| *private ProjectExperienceService*    | projectExperienceService    | service of project experience |
| *private ProjectService*              | projectService              | service of project            |
| *private RequirementService*          | requirementService          | service of requirement        |

#### Methods

> showAllAccount

*public ResJsonTemplate* *showAllAccount()*  

Get the All Account information.

**returns**

a list of accounts information

**parameters**

none

**throws**

GeneralExpection

> getAnAccount

*public ResJsonTemplate getAnAccount(HttpServletRequest, String username)* 

Get an target account information

**returns**

target account information

**parameters**

- HttpServletRequest : HTTP request
- String : username

**throws**

GeneralExpection

> accountAndExperience

*public ResJsonTemplate accountAndExperience(*String username*)*

Get target user's account info and experience

**returns**

target user's account info and experience

**parameters**

- String : username 用户名

**throws**

GeneralExpection

> updateAccount

*public ResJsonTemplate updateAccount(*HttpServletRequest request,String email,String mobile,String name*)*

update account info

**returns**

boolean success or failure

**parameters**

- HttpServletRequest request : HTTP request
- String email : 更新后的电子邮箱
- String mobile : 更新后的手机号码
- String name : 更新后的名字

**throws**

GeneralExpection

> createAuthenticationToken

*public ResJsonTemplate createAuthenticationToken(AccountInfo accountInfo)* 

login

**returns**

token

**parameters**

- AccountInfo accountInfo : 一个特定json文件

**throws**

GeneralExpection

> developerSkill

*public ResJsonTemplate developerSkill(HttpServletRequest request,MultipartFile file,String project_name, String project_region,String project_address,String project_text)* 

Get the developer Skill.

**returns**

developer Skill

**parameters**

- HttpServletRequest request：HTTP request
- MultipartFile file：上传的文件
- String project_name：项目名字
- String project_region：项目领域
- String project_address：项目托管地址
- String project_text：项目描述

**throws**

IOExpection

> updateDeveloperSkill

*public ResJsonTemplate updateDeveloperSkill (HttpServletRequest request,MultipartFile file,String project_name, String project_region,String project_address,String project_text)* 

Update the developer Skill.

**returns**

developer Skill

**parameters**

- HttpServletRequest request：HTTP request
- MultipartFile file：上传的文件
- String project_name：项目名字
- String project_region：项目领域
- String project_address：项目托管地址
- String project_text：项目描述

**throws**

IOExpection

> getDeveloperSkill

*public *ResJsonTemplate getDeveloperSkill(HttpServletRequest request)* 

Get projectExperience

**returns**

List of project Experience

**parameters**

- HttpServletRequest request: HTTP request

**throws**

IOException

> createRequirement

*public ResJsonTemplate createRequirement(HttpServletRequest request,String requirement_name, String requirement_type, int need_manager, Date start_time, Date end_time,String requirement_detail,MultipartFile file, int project_id)* 

Create a new requirement

**returns**

the description of the new requirement

**parameters**

- HttpServletRequest request: HTTP request
- String requirement_name：需求名字
- String requirement_type：需求类型
- int need_manager：是否需要项目经理
- Date start_time：开始时间
- Date end_time：结束时间
- String requirement_detail：具体信息
- MultipartFile file：上传文件
- int project_id：关联项目id

**throws**

IOExpection

> getRequirement

*public ResJsonTemplate getRequirement(HttpServletRequest request)* 

Get the requirement

**returns**

a json contains a requirement entity

**parameters**

- HttpServletRequest request: HTTP request

**throws**

GeneralExpection

> DeteleRequirement

*public ResJsonTemplate DeteleRequirement(HttpServletRequest request, Long id)* 

Delete a target requirement which belong to current user

**returns**

a boolean value to show the result

**parameters**

- HttpServletRequest request：HTTP request
- Long id：requirement id

**throws**

GeneralExpection

> deteleExperience

*public ResJsonTemplate deteleExperience(HttpServletRequest request, Long id)* 

Delete a target Experience which belong to current user

**returns**

a boolean value to show the result

**parameters**

- HttpServletRequest request：HTTP request
- Long id：Experience id

**throws**

GeneralExpection

> GetRequirementDetail

*public ResJsonTemplate GetRequirementDetail(HttpServletRequest request, Long id)* 

Get the Detail of target requirement.

**returns**

a json contains a requirement entity

**parameters**

- HttpServletRequest request：HTTP request
- Long id：requirement id

**throws**

GeneralExpection

> EnrollProject

*public ResJsonTemplate EnrollProject(HttpServletRequest request, Long id)* 

current user enroll project

**returns**

a boolean value to show the result

**parameters**

- HttpServletRequest request：HTTP request
- Long id：project id

**throws**

GeneralExpection

> getRequirement

*public ResJsonTemplate getRequirement()* 

Get the All the requirements

**returns**

a list contains all the requirements

**parameters**

none

**throws**

GeneralExpection

> register

*public ResJsonTemplate register(LoginAccountDto addedUser)*

register a new account

**returns**

the account information

**parameters**

- LoginAccountDto addedUser: 包含账号密码的一个json

**throws**

GeneralExpection

---

### AccountServiceImp

*com.lab409.crowdingsourcing.service* 

_public class AccountServiceImpl_

基础账号服务

#### Fields

| Modifier and Type                  | Field      | Description              |
| :--------------------------------- | :--------- | :----------------------- |
| *private AccountRepository*        | repository | accountRepository        |
| *private StringRedisTemplate*      | repository | stringRedisTemplate      |
| *private UserInfoDetailRepository* | repository | userInfoDetailRepository |
| *private RequirementRepository*    | repository | requirementRepository    |
| *private DevEnrollInfoRepository*  | repository | devEnrollInfoRepository  |

#### Methods

> updateInfo

- public ResJsonTemplate updateInfo(Account account)

update account info

**returns**

the student id

**parameters**

- Account account: a dto

**throws**

GeneralExpection

> register

*public ResJsonTemplate register(LoginAccountDto loginAccountDto)*

register a new account

**returns**

**returns**

a boolean means result

**parameters**

- LoginAccountDto loginAccountDto: a json contains password and username

**throws**

GeneralExpection

> login

*public ResJsonTemplate login(AccountInfo accountInfo)*

login

**returns**

a token to keep a session

**parameters**

- AccountInfo accountInfo: a json contains some account information

**throws**

GeneralExpection

> getAccount

*public Account getAccount(HttpServletRequest request)*

Get the account information.

**returns**

the detail of this user

**parameters**

- HttpServletRequest request: HTTP request

**throws**

GeneralExpection

> GetRequirementDetail

*public HashMap GetRequirementDetail(String username, Long requirementId, int state)*

Get the student name.

**returns**

the student name

**parameters**

- String username: username
- Long requirementId: the id of target requirement
- int state: the state you want to set

**throws**

GeneralExpection

---

### ProjectServiceImpl

*com.lab409.crowdingsourcing.service*.impl

_public class ProjectServiceImpl_

基础项目服务

#### Fields

| Modifier and Type                  | Field      | Description              |
| :--------------------------------- | :--------- | :----------------------- |
| *private AccountRepository*        | repository | accountRepository        |
| *private StringRedisTemplate*      | repository | stringRedisTemplate      |
| *private UserInfoDetailRepository* | repository | userInfoDetailRepository |
| *private RequirementRepository*    | repository | requirementRepository    |
| *private DevEnrollInfoRepository*  | repository | devEnrollInfoRepository  |

#### Methods

> delete project

- public void deleteProject(Long id)

delete target project

**returns**

none

**parameters**

- Long id: the id of target project

**throws**

GeneralExpection

> get all project

*public ResJsonTemplate getAllproject()*

get all project

**returns**

a list contains all projects

**parameters**

none

**throws**

GeneralExpection

> addProject

*public ResJsonTemplate addProject(double cost, int delivery_day, int warrenty_cycle, String address, String description,                                  String username, String project_type, String project_name)*

add a new project

**returns**

a project id which is built right now

**parameters**

- double cost: budget
- int delivery_day:Delivery cycle of this project
- int warrenty_cycle: warrenty cycle of this project
- String address: Project hosting address
- String description: the description of project
- String username: username
- String project_type: project type
- String project_name:project name

**throws**

GeneralExpection

> getProjectList

*public ResJsonTemplate getProjectList(String username)*

get project list

**returns**

a list of target user's projects

**parameters**

- String username: target username

**throws**

GeneralExpection

> GetRequirementDetail

*public ResJsonTemplate getDevelopDetailByProjectId(Long id)*

get a target project's developer info.

**returns**

a list of developers

**parameters**

- Long id: target project id

**throws**

GeneralExpection

> getDeveloperCountbyProjectId

*public ResJsonTemplate getDeveloperCountbyProjectId(Long id)* 

Get the sum number of target project developers

**returns**

the num of developers

**parameters**

- Long id: the id of project

**throws**

GeneralExpection

---

### ProjectExperience

*com.lab409.crowdingsourcing.service.impl*

_public class ProjectExperience_ 

处理与开发项目经验有关的业务逻辑

#### Fields

| Modifier and Type                     | Field                       | Description              |
| :------------------------------------ | :-------------------------- | :----------------------- |
| *private ProjectExperienceRepository* | projectExperienceRepository | jpa of projectExperience |

#### Methods

> addExperience

- 
  public ResJsonTemplate addExperience(Account account,
  MultipartFile file,
  String project_name,
  String project_region,
  String project_address,
  String project_text)



Add Experience of project that have done.

**returns**

ResJsonTemplate<>("201", temp)

**parameters**

- Account account: user's account  
- MultipartFile file : file of description
- String project_name : name of project
- String project_region : region of project
- String project_address: address of project
- String project_text : text description of project

**throws**


IOException




>
> getExperience()
>


public ResJsonTemplate getExperience(Account account)


Get the experience of a project.

**returns**


ResJsonTemplate<>("200",target)


**parameters**

Account account : user's account



>
> updateExperience()
>

- 
  public ResJsonTemplate updateExperience(Account account, MultipartFile file,
  String project_name, String project_region, String project_address, String project_text, int projecr_id)
  ​

Update Experience of project that have done.

**returns**


ResJsonTemplate<>("201", temp)


**parameters**

- Account account, : user's account
- MultipartFile file : file of description
- String project_name : name of project
- String project_region : region of project
- String project_address: address of project
- String project_text : text description of project
- int projecr_id : identity of project

**throws**


IOException





---

### RequirementServiceImpl

*com.lab409.crowdingsourcing.controller* 

_public class RequirementServiceImpl_ 

处理与开发项目有关的业务逻辑

#### Fields

| Modifier and Type                 | Field                   | Description        |
| :-------------------------------- | :---------------------- | :----------------- |
| *public RequirementRepository*    | requirementRepository   | jpa of requirement |
| *private DevEnrollInfoRepository* | devEnrollInfoRepository | jpa of development |

#### Methods

>
> deleteRequirement
>

- deleteRequirement(Long id)

delete the student requirement by id.

**returns**

message of whether delete action is successful.

**parameters**

- long id : id of requirement



>
> addRequirement
>


public ResJsonTemplate addRequirement(Account account, String requirement_name,
​	String requirement_type, int need_manager,
​	Date start_time, Date end_time,
​	String requirement_detail, MultipartFile file,
​	int project_id) throws IOException


Add requirement.

**returns**

message of whether add action is successful.

**parameters**

- Account account : user's account
- String requirement_name : name of requirement
- String requirement_type : type of requirement
- int need_manager : 1 yes, 0 no.
- Date start_time : start time 
- Date end_time : end time
- String requirement_detail ： details
- MultipartFile file : file of description
- int project_id : identity of project

**throws**


IOException




>
> getRequirement
>


public ResJsonTemplate getRequirement(Account account)


get requirement by identity.

**returns**

details of requirement.

**parameters**

- Account account : user's account


**throws**


IOException

------



>
> updateRequirement
>


public ResJsonTemplate updateRequirement(Account account, Long reId, String requirement_name,String 	requirement_type, int need_manager, Date start_time,Date end_time, String requirement_detail, MultipartFile file,int state) 	throws IOException


Add requirement.

**returns**

message of whether add action is successful.

**parameters**

- Account account : user's account
- String requirement_name : name of requirement
- String requirement_type : type of requirement
- int need_manager : 1 yes, 0 no.
- Date start_time : start time 
- Date end_time : end time
- String requirement_detail ： details
- MultipartFile file : file of description
- int project_id : identity of project


**throws**


IOException

------



>
> addEnrollInfo
>


public ResJsonTemplate addEnrollInfo(DevEnrollInfo devEnrollInfo)


Add enroll information.

**returns**

details of add action is successful.

**parameters**

- DevEnrollInfo devEnrollInfo : information of development enroll


**throws**


IOException

---

### MD5Util

*com.lab409.crowdingsourcing.util* 

_public class **MD5Util**_ 

处理与开发项目有关的业务逻辑

#### Fields

| Modifier and Type            | Field      | Description        |
| :--------------------------- | :--------- | :----------------- |
| *public static final String* | encryModel | type of encryption |

#### Constructors

> Student(String str)

Generate the student instance by student's id.

**parameters**

- str :  type of encryption

#### Methods

> encrypt

- public static String encrypt(String algorithm, String str)

do the MD5 encryption

**returns**

MD5 of str

**parameters**

String algorithm : type of encryption

str : raw data
