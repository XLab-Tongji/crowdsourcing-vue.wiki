# 概要设计规约

## 原型设计

前端页面设计

### 主页

![Homepage](images/high-level_design/Homepage.png)

### 登录 

![Login](images/high-level_design/Login.png)

### 注册

![Register](images/high-level_design/Register.png)

### 个人中心 （限登录后）

![PersonalCenter](images/high-level_design/PersonalCenter.png)

### 个人项目经历 （限登录后）

![PersonalCenter-Experience](images/high-level_design/PersonalCenter-Experience.png)

### 个人参与项目 （限登录后）

![PersonalCenter-Projects](images/high-level_design/PersonalCenter-Projects.png)

### 个人需求 （限登录后）

![PersonalCenter-Requirement](images/high-level_design/PersonalCenter-Requirement.png)

### 修改个人信息 （限登录后）

![ProsonalCenter-ModifyInfo](images/high-level_design/ProsonalCenter-ModifyInfo.png)

### 新建/修改项目经历 （限登录后）

![PersonalCenter-NewExperience](images/high-level_design/PersonalCenter-NewExperience.png)

### 新建/修改个人需求 （限登录后）

![PersonalCenter-NewRequirement](images/high-level_design/PersonalCenter-NewRequirement.png)

### 全站项目

![Project-All](images/high-level_design/Project-All.png)

### 项目详情

![Project-Detail](images/high-level_design/Project-Detail.png)

### 开发者详情

![PersonalCenter-DeveloperDetail](images/high-level_design/PersonalCenter-DeveloperDetail.png)

### 管理员页面 （限登录后）

![PersonalCenter-Admin-Users](images/high-level_design/PersonalCenter-Admin-Users.png)

![PersonalCenter-Admin-Projects](images/high-level_design/PersonalCenter-Admin-Projects.png)

## 业务架构

![business architecture](images/high-level_design/business_architecture.png)

## 技术架构

![technology architecture](images/high-level_design/tech_architecture.png)

## 部署结构

![deployment topology](images/high-level_design/deployment.png)

## 数据建模

### 实体-关系设计

![ER sample](images/high-level_design/ERdiagram.png)

### 数据库设计

**Table: Account**

|   Column    |     Type     | Description                   |
| :---------: | :----------: | :---------------------------- |
| account_id  | big integer  | key, identifier               |
| create_time |   datetime   | moment of the account created |
|   dev_id    | big integer  | identifier of developer       |
|    email    | varchar(255) | email address                 |
| ext_params  | varchar(255) |                               |
|    icon     | varchar(255) | should be a small image       |
|   info_id   | big integer  |                               |
|   mobile    | varchar(255) | mobile number                 |
|    name     | varchar(255) | nickname of user              |
|  password   | varchar(255) | md5                           |
|   role_id   | big integer  | foreign key of role table     |
| update_time |   datetime   | date when change properties   |
|  username   | varchar(255) |                               |

**Table: account_login_log**

|   Column    |     Type     | Description                  |
| :---------: | :----------: | :--------------------------- |
|     id      | big integer  | key, identifier              |
| account_id  | big integer  | foreign key of account table |
| create_time |   datetime   | datetime when create this    |
|   device    | varchar(255) | desktop or mobile devices    |
| expire_time |   datetime   | after this ,will be useless  |
|     ip      | varchar(255) | where to visit               |
|    plat     | varchar(255) |                              |
|    token    | varchar(255) | use this to authentication   |
|  username   | varchar(255) |                              |

**Table: attach**

|   Column    |     Type     | Description                        |
| :---------: | :----------: | ---------------------------------- |
|  attach_id  | big integer  | key, identifier                    |
| attach_name | varchar(255) | can be duplicated                  |
| attach_type | varchar(255) | type of attach submitted           |
| attach_url  | varchar(255) | united resource location of attach |
| create_time |   datetime   | moment of the account created      |
|   is_del    |     bit      | 0 or 1                             |
|  meta_data  | varchar(255) |                                    |
|    size     |     int      | size of the file                   |
| update_time |   datetime   | update time of the attach          |
|  username   | varchar(255) |                                    |

**Table: dev_enroll_info**

|   Column    |     Type     | Description                    |
| :---------: | :----------: | ------------------------------ |
|     id      | big integer  | key, identifier                |
| enroll_date |   datetime   | moment when the project enroll |
| project_id  | big integer  | foreign key of project table   |
|  username   | varchar(255) |                                |

**Table:developer**

|   Column    |     Type     | Description                    |
| :---------: | :----------: | ------------------------------ |
|   dev_id    | big integer  | key, identifier                |
| enroll_date |   datetime   | moment when the project enroll |
| account_id  | big integer  | foreign key of account table   |
|  dev_domin  | varchar(255) |                                |
|  dev_intro  | varchar(255) | introduction of dev            |
|  ext_param  | varchar(255) |                                |
|  username   | varchar(255) |                                |

**Table: developing_info**

|    Column    |     Type     | Description                  |
| :----------: | :----------: | ---------------------------- |
|      id      | big integer  | key, identifier              |
|  project_id  | big integer  | foreign key of project table |
|   username   | varchar(255) |                              |
| confirm_date |   datetime   | moment when it is confirmed  |

**Table: mart_git_connection**

|     Column      |    Type     | Description               |
| :-------------: | :---------: | ------------------------- |
| mart_account_id | big integer | key, identifier           |
| git_account_id  | big integer | identifier of git account |

**Table: project**

|      Column      |     Type     | Description                         |
| :--------------: | :----------: | ----------------------------------- |
|    project_id    | big integer  | key, identifier                     |
|     address      | varchar(255) |                                     |
|       cost       |     int      | how much the project will cost      |
|   create_date    |   datetime   | moment of the project created       |
|  delivery_cycle  |     int      | how many days should be done        |
|   description    | varchar(255) | description of the project          |
| enroll_stop_time |   datetime   | when the enroll will stop           |
|       file       |   tinyblob   |                                     |
|   project_name   | varchar(255) | name of the project                 |
|  project_state   |     int      | enrolling or developing or finished |
|   project_type   | varchar(255) | different types of project          |
|   update_date    |   datetime   | moment when it's updated            |
|     username     | varchar(255) |                                     |
|  warranty_cycle  |     int      |                                     |

**Table: project_experience**

|     Column      |     Type     | Description                     |
| :-------------: | :----------: | ------------------------------- |
|       id        | big integer  | key, identifier                 |
|   account_id    | big integer  | foreign key of account table    |
|   certificate   |   longblob   |                                 |
| project_address | varchar(255) | same as address in project      |
|  project_name   | varchar(255) | same as project_name in project |
| project_region  | varchar(255) | region of the project           |
|  project_text   | varchar(255) | description                     |

**Table: requirement**

|       Column       |     Type     | Description                  |
| :----------------: | :----------: | ---------------------------- |
|         id         | big integer  | key, identifier              |
|     creator_id     | big integer  | identifier of creator        |
|      end_time      |   datetime   | end time of enroll           |
|        file        |   tinyblob   |                              |
|    need_manager    |     int      | if this project need manager |
|  requirement_name  | varchar(255) | name of requirement          |
| requirement_state  |     int      | state of requirement         |
|  requirement_type  |     int      | type of requirement          |
| requirement_detail | varchar(255) | descriptions                 |
|     start_time     |   datetime   | start time of enroll         |
|     project_id     | big integer  | foreign key of project table |

**Table:role**

|  Column   |     Type     | Description     |
| :-------: | :----------: | --------------- |
|  role_id  | big integer  | key, identifier |
| role_name | varchar(255) | name of role    |

**Table:user_info_detail**

|   Column   |     Type     | Description              |
| :--------: | :----------: | ------------------------ |
|     id     | big integer  | key, identifier          |
|   gender   |     int      | male or female           |
|   idcard   | varchar(255) | citizen id of a person   |
| profession | varchar(255) |                          |
|  realname  | varchar(255) | name on the citizen card |

## 接口规约

---
### */api/session*   

#### 接口描述

已注册用户登录。

#### 请求方式
POST
#### 请求头
|  Key| Required | value |
|:-:|:-:|:-|:-:|:-|
|Authorization | No |
|Conent-Type | Yes |application/json|


#### 请求参数

| Name |  Required | Type | Default value | Description |
|:-:|:-:|:-|:-:|:-|
| username | true |string | "" |user name |
| password | true |string | ""|user password |

#### 返回头
|  code|type|Description|Content-Type|
|:-:|:-:|:-|:-:|:-|
| 200 |number|response success|application/json|
| 500 |number|server error|application/json|

#### 返回结果
| Name |  Required | Type | Description|
|:----|:--------:|:--:|
| status | true |string |200: login succes  ; 404: user doesn't exit;|
| result： | true | object| user information|
| + tokenid|true|string| token id|
| + username|true|string|account name|
| + realname|true|string|real name|
| + email|true|string|user's email |
| + mobile|true|string|user's phone number|

#### 示例请求

```
http://10.60.38.173:30001/api/session
```
```
{
 "username":"cpx",
 "password":"123456"
 }
```
#### 示例结果

```
{
    "status": "200",
    "result": {
        "tokenid": "7d98d138afa6efd54a88e601506eccb7",
        "username": "cpx",
        "realname": "成派宣",
        "mobile": "sasasas",
        "email": "sasasas"
    }
}
```
---
### */api/register*   

#### 接口描述

未注册用户新建账户。

#### 请求方式
POST
#### 请求头
|  Key| Required | Value |
|:-:|:-:|:-|
|Authorization | No |
|Conent-Type | Yes |application/json|

#### 参数

| Name |  Required | Type | Default value | Description |
|:-|:-:|:-:|:-:|:-|
| username | true |string | "" |account name |
| password | true |string | ""|account password |
| email | true |string | ""|user email |

#### 返回头
|  code|type|Description|Content-Type|
|:-:|:-:|:-|:-:|:-|
| 200 |number|response success|application/json|
| 500 |number|server error|application/json|

#### 返回结果
| Name |  Required | Type | Description|
|:----|:--------|:--|
| status | true |string |201: register succes; 400:register fail;|
| result： | true | string|description of weather your register success |

#### 示例请求

```
http://10.60.38.173:30001/api/register
```
```
{
    "username": "shilie", 
    "email": "121212323", 
    "password": "123456"
}
```
#### 示例结果

```
{
    "status": "201",
    "result": "注册成功"
}
```
---
### */api/account*   

#### 接口描述

修改个人信息。

#### 请求方式
POST
#### 请求头
|  Key| Required | Value |
|:-:|:-:|:-|:-:|:-|
|Authorization | Yes |cc1e0fbe14779d3958efc295e5b28f8a|
|Conent-Type | Yes |application/x-www-form-urlencoded|

#### 参数

| Name |  Required | Type | Default value | Description |
|:-|:-:|:-:|:-:|:-|
| name | true |string | "" |account name |
| email | true |string | ""|user email |
| mobile | true |string | ""|user phone number |

#### 返回头
|  code|type|Description|Content-Type|
|:-:|:-:|:-|:-:|:-|
| 200 |number|response success|application/json|
| 500 |number|server error|application/json|

#### 返回结果
| Name |  Required | Type | Description|
|:----|:--------:|:--:|
| status | true |string |200: modify succes; 400:modify fail;|
| result： | true | string|description of weather your modify success |

#### 示例请求

```
http://10.60.38.173:30001/api/account
```
```
name:wujie
email:wiiwiwiwiwiwiw
mobile:sasasasasasasas
```
#### 示例结果

```
{
    "status": "200",
    "result": "修改成功"
}
```
---
### */api/user/projectExperience*   

#### 接口描述

获取用户项目经历。

#### 请求方式
GET
#### 请求头
|  Key| Required | Value |
|:-:|:-:|:-|:-:|:-|
|Authorization | Yes |cc1e0fbe14779d3958efc295e5b28f8a|
|Conent-Type | No |


#### 参数
None

#### 返回头
|  code|type|Description|Content-Type|
|:-:|:-:|:-|:-:|:-|
| 200 |number|response success|application/json|
| 500 |number|server error|application/json|

#### 返回结果
| Name |  Required | Type | Description|
|:----|:--------:|:--:|
| status | true |string |200: Request succes;400:Request fail ;401:Lack of authority;|
| result： | true | object| |
| + id | true | number| project id |
| + accountId | true | number| account id|
| + certificate | false | file| |
| + projectName | true | string| project's name |
| + projectRegion | true | string| project's type |
| + projectAddress | true | string| project's url address |
| + projectText | true | string | project's dexcription|

#### 示例请求

```
http://10.60.38.173:30001/api/user/projectExperience
```
#### 示例结果

```
{
    "status": "200",
    "result": [
        {
            "id": 1,
            "accountId": 14,
            "certificate": null,
            "projectName": "1",
            "projectRegion": "web",
            "projectAddress": "1",
            "projectText": "1"
        },
        {
            "id": 5,
            "accountId": 14,
            "certificate": null,
            "projectName": "\"123\"",
            "projectRegion": "\"ios\"",
            "projectAddress": "\"wu\"",
            "projectText": "\"no\""
        }
    ]
}
```
---
### */api/user/projectExperience*   

#### 接口描述

新增用户项目经历。

#### 请求方式
POST
#### 请求头
|  Key| Required |  Value|
|:-:|:-:|:-|:-:|:-|
|Authorization | Yes |cc1e0fbe14779d3958efc295e5b28f8a|
|Conent-Type | Yes |application/x-www-form-urlencoded|

#### 参数
| Name |  Required | Type | Default value | Description |
|:-|:-:|:-:|:-:|:-|
| project_name | true |string | "" |project's name |
| project_region | true |string | ""|project's type |
| project_address | true |string | ""|project's url address |
| project_text | true |string | ""|project's description |

#### 返回头
|  code|type|Description|Content-Type|
|:-:|:-:|:-|:-:|:-|
| 200 |number|response success|application/json|
| 500 |number|server error|application/json|

#### 返回结果
| Name |  Required | Type | Description|
|:----|:--------:|:--:|
| status | true |string |201:Add succes;400:Add fail ;401:Lack of authority;|
| result： | true | object| |
| +  id | true | number| project id |
| + accountId | true | number| account id|
| + certificate | false | file| |
| + projectName | true | string| project's name |
| + projectRegion | true | string| project's type |
| + projectAddress | true | string| project's url address |
| + projectText | true | string | project's dexcription|

#### 示例请求

```
http://10.60.38.173:30001/api/user/projectExperience
```
```
project_name:ssss
project_region:微信小程序
project_address:ssssssssssssssss
project_text:sssssssssssssssssssssssss
```
#### 示例结果

```
{
    "status":"201",
    "result":{
        "id":59,
        "accountId":14,
        "certificate":null,
        "projectName":"ssss",
        "projectRegion":"微信小程序",
        "projectAddress":"ssssssssssssssss",
        "projectText":"sssssssssssssssssssssssss"
    }
}
```
---
### */api/user/projectExperience*   

#### 接口描述

修改指定项目经历信息。

#### 请求方式
PUT
#### 请求头
|  Key| Required | value |
|:-:|:-:|:-|:-:|:-|
|Authorization | Yes |cc1e0fbe14779d3958efc295e5b28f8a|
|Conent-Type | Yes |application/x-www-form-urlencoded|

#### 参数
| Name |  Required | Type | Default value | Description |
|:-|:-:|:-:|:-:|:-|
| project_id | true |number |  |project's id |
| project_name | true |string | "" |project's name |
| project_region | true |string | ""|project's type |
| project_address | true |string | ""|project's url address |
| project_text | true |string | ""|project's description |

#### 返回头
|  code|type|Description|Content-Type|
|:-:|:-:|:-|:-:|:-|
| 200 |number|response success|application/json|
| 500 |number|server error|application/json|

#### 返回结果
| Name |  Required | Type | Description|
|:----|:--------:|:--:|
| status | true |string |201:Modify succes;400:Modify fail ;401:Lack of authority;|
| result： | true | object| |
| + id | true | number| project id |
| + accountId | true | number| account id|
| + certificate | false | file| |
| + projectName | true | string| project's name |
| + projectRegion | true | string| project's type |
| + projectAddress | true | string| project's url address |
| + projectText | true | string | project's dexcription|

#### 示例请求

```
http://10.60.38.173:30001/api/user/projectExperience
```
```
project_id:1
project_name:12212121
project_region:web
project_address:web
project_text:1
```
#### 示例结果

```
{
    "status":"201",
    "result":{
        "id":1,
        "accountId":14,
        "certificate":null,
        "projectName":"12212121",
        "projectRegion":"web",
        "projectAddress":"web",
        "projectText":"1"
    }
}
```
---
### */api/user/projectExperience*   

#### 接口描述

删除指定项目经历。

#### 请求方式
Delete
#### 请求头
|  Key| Required |  value|
|:-:|:-:|:-|:-:|:-|
|Authorization | Yes |cc1e0fbe14779d3958efc295e5b28f8a|
|Conent-Type | No ||

#### 参数
none

#### 返回头
|  code|type|Description|Content-Type|
|:-:|:-:|:-|:-:|:-|
| 200 |number|response success|application/json|
| 500 |number|server error|application/json|

#### 返回结果
| Name |  Required | Type | Description|
|:----|:--------:|:--:|
| status | true |string |200:Delete succes;400:Delete fail ;401:Lack of authority;|
| result： | true | String|Description of weather your delete sucess |

#### 示例请求

```
http://10.60.38.173:30001/api/user/projectExperience
```
#### 示例结果

```
{
    "status":"200",
    "result":"删除成功"
}
```
---
### */api/project*   

#### 接口描述

获取用户参加的所有项目。

#### 请求方式
GET
#### 请求头
|  Key| Required | value |
|:-:|:-:|:-|:-:|:-|
|Authorization | Yes |cc1e0fbe14779d3958efc295e5b28f8a|
|Conent-Type | No ||

#### 参数
none

#### 返回头
|  code|type|Description|Content-Type|
|:-:|:-:|:-|:-:|:-|
| 200 |number|response success|application/json|
| 500 |number|server error|application/json|

#### 返回结果
| Name |  Required | Type | Description|
|:----|:--------:|:--:|
| status | true |string |200:Require succes;400:Require fail ;401:Lack of authority;|
| result： | true | list| |
| + project_id | true | number| project id |
| + project_name | true | string| project's name |
| + project_type | true | string| project's type |
| + project_state | true | number| project's state |

#### 示例请求

```
http://10.60.38.173:30001/api/project
```
#### 示例结果

```
{
    "status":"200",
    "result":[
    {
        "project_id":1,
        "project_name":"aaaaaaaaaa",
        "project_type":"APP开发",
        "project_state":0
    },
    {
        "project_id":2,
        "project_name":"aaaaaaaaaa",
        "project_type":"APP 开发",
        "project_state":0
    }]
}
```
---
### */api/requirement*   

#### 接口描述

获取用户创建的全部需求。

#### 请求方式
GET
#### 请求头
|  Key| Required |  value|
|:-:|:-:|:-|:-:|:-|
|Authorization | Yes |cc1e0fbe14779d3958efc295e5b28f8a|
|Conent-Type | No ||

#### 参数
none

#### 返回头
|  code|type|Description|Content-Type|
|:-:|:-:|:-|:-:|:-|
| 200 |number|response success|application/json|
| 500 |number|server error|application/json|

#### 返回结果
| Name |  Required | Type | Description|
|:----|:--------:|:--:|
| status | true |string |200:Require succes;400:Require fail ;401:Lack of authority;|
| result： | true | list| |
| + requirement_id | true | number| project id |
| + requirement_name | true | string| project's name |
| + requirement_type | true | string| project's type |
| + requirement_state | true | number| project's state |

#### 示例请求

```
http://10.60.38.173:30001/api/requirement
```
#### 示例结果

```
{
    "status": "200",
    "result": [
        {
            "requirement_id": 2,
            "requirement_name": "又是一个测试的需求",
            "requirement_type": "web",
            "requirement_state": 2
        },
        {
            "requirement_id": 4,
            "requirement_name": "test",
            "requirement_type": "test",
            "requirement_state": 1
        }
    ]
}
```
---
### *api/project/add*   

#### 接口描述

新建项目。

#### 请求方式
POST
#### 请求头
|  Key| Required | value |
|:-:|:-:|:-|:-:|:-|
|Authorization | Yes |a154603bf45e2cf5463b05aa83548076|
|Conent-Type | Yes | application/x-www-form-urlencoded|

#### 参数
| Name |  Required | Type | Default value | Description |
|:-|:-:|:-:|:-:|:-|
|project_name|true|String|""|project name|
|project_type|true|String|""|project type|
|cost|true|number|0|project cost|
|delivery_cycle|true|number|5|project delivery time|
|warranty_cycle|true|number|10|project latest delivery time|
|address|true|String|""|project url address|
|description|true|String|project description|
|file|false|||

#### 返回头
|  code|type|Description|Content-Type|
|:-:|:-:|:-:|:-|
| 200 |number|response success|application/json|
| 500 |number|server error|application/json|

#### 返回结果
| Name |  Required | Type | Description|
|:-:|:-:|:-:|:-|
| status | true |string |200: Add success;400:Add fail ;401:Lack of authority;|
|result|true|var|success decription|
#### 示例请求

```
http://10.60.38.173:30001/api/project/add
```
```
project_name:bbbbbbb
project_type:APP 开发
cost:0
delivery_cycle:5
warranty_cycle:10
address:上海
description:bbbbbbbbbbbbbbbbbbbbbbbb
```
#### 示例结果

```
{
    "status":"200",
    "result":25
}
```
---
### */api/requirement*   

#### 接口描述

新建需求。

#### 请求方式
POST
#### 请求头
|  Key| Required | value |
|:-:|:-:|:-|:-:|:-|
|Authorization | Yes |a154603bf45e2cf5463b05aa83548076|
|Conent-Type | Yes | application/x-www-form-urlencoded|

#### 参数
| Name |  Required | Type | Default value | Description |
|:-|:-:|:-:|:-:|:-|
|project_id|true|number||project id|
|requirement_name|true|String|""|requirement name|
|requirement_type|true|String|""|project type|
|start_time|true|date|0|requirement start time|
|end_time|true|date|0|requirement end time|
|need_manager|true|number|0|if you need a manager|
|requirement_detail|true|String|""|requirment description|
|file|false|||

#### 返回头
|  code|type|Description|Content-Type|
|:-:|:-:|:-:|:-|
| 200 |number|response success|application/json|
| 500 |number|server error|application/json|

#### 返回结果
| Name |  Required | Type | Description|
|:-:|:-:|:-:|:-|
| status | true |string |201: Add success;400:Add fail ;401:Lack of authority;|
|result|true|var|success decription|
#### 示例请求

```
http://10.60.38.173:30001/api/requirement
```
```
project_id:25
requirement_name:bbbbbbb
requirement_type:APP 开发
start_time:2018-01-16
end_time:2018-01-24
need_manager:1
requirement_detail:bbbbbbbbbbbbbbbbbbbbbbbb
(empty)
```
#### 示例结果

```
{
    "status":"201",
    "result":"创建需求成功"
}
```
---
### */api/requirement/{id}*   

#### 接口描述

获取指定需求的详细信息。

#### 请求方式
GET
#### 请求头
|  Key| Required | value |
|:-:|:-:|:-|:-:|:-|
|Authorization | Yes |a154603bf45e2cf5463b05aa83548076|
|Conent-Type | No ||

#### 参数
| Name |  Required | Type | Default value | Description |
|:-:|:-:|:-:|:-:|:-|
|project_id|true|number||project id|

#### 返回头
|  code|type|Description|Content-Type|
|:-:|:-:|:-:|:-|
| 200 |number|response success|application/json|
| 500 |number|server error|application/json|

#### 返回结果
| Name |  Required | Type | Description|
|:-|:-:|:-:|:-|
| status | true |string |200: Request success;400:Request fail ;401:Lack of authority;404:requirement dosen't exit|
|result:|true|object||
|developerList:|true|list||
|+ username|true|string| participants username|
|+ mobile|true|string| participants mobile|
|+ email|true|string| participants email|
|requiement:|true|object||
|+ creatorId|true|number|creator account id|
|+ id|true|number|requirement id|
|+ projectId|true|number|project id|
|+ requirementName|true|String|requirement  name|
|+ requirementState|true|number|requirement state|
|+ requirementType|true|string|requirement  type|
|+ requirementDetail|true|string|requirement decription|
|+ startTime|true|date|requirement start time|
|+ endTime|true|date|requirement end time|
|+ needManager|true|number|if you need a manager|
|+ file|false|||

#### 示例请求

```
http://10.60.38.173:30001/api/requirement/4
```

#### 示例结果

```
{
    "status":"200",
    "result":{
        "requirement":{
            "id":4,
            "requirementName":"test",
            "requirementType":"test",
            "startTime":1424534400000,
            "endTime":1426953600000,
            "needManager":0,
            "requirementDetail":"test",
            "file":null,
            "requirementState":1,
            "creatorId":14,
            "projectId":2
        },
        "developerList":[
            {"username":"cpx","email":"mkmkmkkmkmkk","mobile":"kkjkjkjkjk"},
            {"username":"shikun","email":"123123@qq.com","mobile":"18723282873"}
        ]
    }
}
```
---
### */api/requirement/{id}*   

#### 接口描述

修改指定需求的详细信息。

#### 请求方式
POST
#### 请求头
|  Key| Required | value |
|:-:|:-:|:-|:-:|:-|
|Authorization | Yes |8ca5ed498eb4c3541608691b5d654256|
|Conent-Type | Yse |application/x-www-form-urlencoded|

#### 参数
| Name |  Required | Type | Default value | Description |
|:-|:-:|:-:|:-:|:-|
|requirement_name|true|String|""|requirement new name|
|requirement_type|true|String|""|requirement new type|
|requirement_state|true|number||requirement new state|
|requirement_detail|true|String|""|requirement new detail|
|need_manager|true|number|0||
|start_time|true|date||requirement new start date|
|end_tiom|true|date||requirement new end date|

#### 返回头
|  code|type|Description|Content-Type|
|:-:|:-:|:-:|:-|
| 200 |number|response success|application/json|
| 500 |number|server error|application/json|

#### 返回结果
| Name |  Required | Type | Description|
|:-|:-:|:-:|:-|
| status | true |string |200: Modify success;400:Modify fail ;401:Lack of authority;404:requirement dosen't exit|
|result:|true|string | response descrition|

#### 示例请求

```
http://10.60.38.173:30001/api/updateRequirement/4
```
```
requirement_name:testbbbbbbb
requirement_type:test
start_time:2015-02-22
end_time:2015-03-22
need_manager:0
requirement_detail:test
requirement_state:1
(empty)
```
#### 示例结果

```
{   
    "status":"200",
    "result":"更新成功"
}
```
---
### */api/requirement/{id}*   

#### 接口描述

删除指定需求。

#### 请求方式
Delete
#### 请求头
|  Key| Required | value |
|:-:|:-:|:-|:-:|:-|
|Authorization | Yes |8ca5ed498eb4c3541608691b5d654256|
|Conent-Type | No ||

#### 参数
| Name |  Required | Type | Default value | Description |
|:-:|:-:|:-:|:-:|:-|
|requirement_id|true|number||requirement id|

#### 返回头
|  code|type|Description|Content-Type|
|:-:|:-:|:-:|:-|
| 200 |number|response success|application/json|
| 500 |number|server error|application/json|

#### 返回结果
| Name |  Required | Type | Description|
|:-|:-:|:-:|:-|
| status | true |string |200: Delete success;400:Delete fail ;401:Lack of authority;404:requirement dosen't exit|
|result:|true|string | response descrition|

#### 示例请求

```
http://10.60.38.173:30001/api/requirement/5
```
#### 示例结果

```
{
    "status":"200",
    "result":"删除成功"
}
```
---
### */api/requirements*   

#### 接口描述

获取全站需求。

#### 请求方式
GET
#### 请求头
|  Key| Required | value |
|:-:|:-:|:-|:-:|:-|
|Authorization | Yes |8ca5ed498eb4c3541608691b5d654256|
|Conent-Type | No ||

#### 参数
none

#### 返回头
|  code|type|Description|Content-Type|
|:-:|:-:|:-:|:-|
| 200 |number|response success|application/json|
| 500 |number|server error|application/json|

#### 返回结果
| Name |  Required | Type | Description|
|:-|:-:|:-:|:-|
| status | true |string |200: Request success;400:Request fail|
|result:|true|list ||
|+ creatorId|true|number|creator account id|
|+ id|true|number|requirement id|
|+ projectId|true|number|project id|
|+ requirementName|true|String|requirement  name|
|+ requirementState|true|number|requirement state|
|+ requirementType|true|string|requirement  type|
|+ requirementDetail|true|string|requirement decription|
|+ startTime|true|date|requirement start time|
|+ endTime|true|date|requirement end time|
|+ needManager|true|number|if you need a manager|
|+ file|false|||
#### 示例请求

```
http://10.60.38.173:30001/api/requirements
```
#### 示例结果

```
{
    "status":"200",
    "result":[
        {"id":2,
        "requirementName":"又是一个测试的需求",
        "requirementType":"web",
        "startTime":1513699200000,
        "endTime":1511884800000,
        "needManager":1,
        "requirementDetail":"需求需求需求",
        "file":null,
        "requirementState":2,
        "creatorId":14,"projectId":2
        },
        {"id":4,
        "requirementName":"testbbbbbbb",
        "requirementType":"test",
        "startTime":1424534400000,
        endTime":1426953600000,
        "needManager":0,
        "requirementDetail":"test",
        "file":null,
        "requirementState":1,
        "creatorId":14,
        "projectId":2
        }
    ]
}
```
---
### *api/requirement/{id}/enroll*   

#### 接口描述

参与指定项目。

#### 请求方式
POST
#### 请求头
|  Key| Required | value |
|:-:|:-:|:-|:-:|:-|
|Authorization | Yes |8ca5ed498eb4c3541608691b5d654256|
|Conent-Type | Yes | application/json|

#### 参数
none

#### 返回头
|  code|type|Description|Content-Type|
|:-:|:-:|:-:|:-|
| 200 |number|response success|application/json|
| 500 |number|server error|application/json|

#### 返回结果
| Name |  Required | Type | Description|
|:-|:-:|:-:|:-|
| status | true |string |200: Sign success;400:this is your own project;401:you already enroll；404: project dosen't exist|
|result:|true|string | response description|
#### 示例请求

```
http://10.60.38.173:30001/api/requirement/8/enroll
```
#### 示例结果

```
{
    "status":"400",
    "result":"该项目为自己创建，不能报名"
}
```
---
### */api/accountAndExperience*   

#### 接口描述

查看指定用户的公开信息。

#### 请求方式
GET
#### 请求头
|  Key| Required | value |
|:-:|:-:|:-|:-:|:-|
|Authorization | Yes |ddd31cbf70b7770a2cdfd8883068d75f|
|Conent-Type | No|

#### 参数
| Name |  Required | Type | Default value | Description |
|:-:|:-:|:-:|:-:|:-|
|username|true|string||account name|

#### 返回头
|  code|type|Description|Content-Type|
|:-:|:-:|:-:|:-|
| 200 |number|response success|application/json|
| 500 |number|server error|application/json|

#### 返回结果
| Name |  Required | Type | Description|
|:-|:-:|:-:|:-|
| status | true |string |200: Request success;400:this user dosen't exist|
|result:|true|object | |
|+ accountId|true|number|account id|
|+ name|true|string|account name|
|+ email|true|string|account email|
|+ mobile|true|string|account phone number|
|+ projectExperiences|true|list|
|+ + id|true|number|project id|
|+ + projectName|true|string|project name|
|+ + projectRegion|true|string|project type|
|+ + projectAddress|true|string|project url address|
|+ + projectText|true|string|project description|
|+ + certificate|true|||
#### 示例请求

```
http://10.60.38.173:30001/api/accountAndExperience?username=shikun
```
#### 示例结果

```
{
    "status":"200",
    "result":{
        "name":"shikun",
        "accountId":41,
        "email":"18723282873",
        "mobile":"123123@qq.com",
        "projectExperiences":[
            {"id":58,
            "accountId":41,
            "certificate":null,
            "projectName":"众包项目",
            "projectRegion":"Web项目",
            "projectAddress":"http://www.baidu.com",
            "projectText":"众包开发项目"}
        ]
    }
}
```
---