# REST API Interface

## 1. Category Operations

### 1.1. GET Category Operation 

#### 1.1.1. GET Category Operation Request
This operation is used to retrieve the details of a Category object/entity

| Operation Name | Verb  | Uri               |
|:-------------- |:------| ------------------|
| getCategory    | GET   | /categories/<id>  |

#### 1.1.2. GET Category Operation Response

| Attribute           | Type                       | Notes                                  |
|:--------------------|:---------------------------|:---------------------------------------|
| "status":{          | String                     | Required                               |
|   "reqStatus":      | String                     | Required: SUCCESS, ERROR or WARNING    |
|   "messages":[{     | Collection [messages]      | Optional (0, N)                        |
|     "msgCode":      | String                     | Required                               |
|     "msgValues":[]  | Collection [String]        | Optional                               |
|     "msgText":      | String                     | Optional                               |
|     }]}             |                            |                                        |
| "data":{            |                            | Optional (0,1)                         |
|   "category":{      | Category item              | Required (1,1)                         |
|     "id":           | String                     | Required                               |
|     "name":         | String                     | Required                               |
|     "parentId":     | String                     | Required                               |
|     "description":  | String                     | Optional                               |
|  }                  |                            |                                        |
| }}                  |                            |                                        |

### 1.2. QUERY Categories Operation 

#### 1.2.1. QUERY Categories Operation Request
This operation is used to retrieve a list of Category objects/entities

| Operation Name | Verb  | Uri               |
|:-------------- |:------| ------------------|
| getCategories  | GET   | /categories       |

#### 1.2.2. QUERY Categories Operation Response

| Attribute           | Type                       | Notes                                  |
|:--------------------|:---------------------------|:---------------------------------------|
| "status":{          | String                     | Required                               |
|   "reqStatus":      | String                     | Required: SUCCESS, ERROR or WARNING    |
|   "messages":[{     | Collection [messages]      | Optional (0, N)                        |
|     "msgCode":      | String                     | Required                               |
|     "msgValues":[]  | Collection [String]        | Optional                               |
|     "msgText":      | String                     | Optional                               |
|     }]}             |                            |                                        |
| "data":{            |                            | Optional (0,1)                         |
|   "categories":[{   | Collection [categories]    | Required (1,N)                         |
|     "id":           | String                     | Required                               |
|     "name":         | String                     | Required                               |
|     "parentId":     | String                     | Required                               |
|     "description":  | String                     | Optional                               |
|   }]                |                            |                                        |
| }}                   |                            |                                        |

