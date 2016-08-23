# REST API Interface

## 1. Category Operations

### 1.1. GET Category Operation 

1.1.1. GET Category Operation Request
This operation is used to retrieve the details of a Category object/entity

| Operation Name | Verb  | Uri               |
|:-------------- |:------| ------------------|
| getCategory    | GET   | /categories/<id> |

1.1.2. GET Category Operation Response

| Attribute           | Type                       | Notes                                  |
|:--------------------|:---------------------------|:---------------------------------------|
| "status":{          | String                     | Required                               |
|   "reqStatus":      | String                     | Required: SUCCESS, ERROR or WARNING    |
|   "messages":[{     | Collaction [messages]      | Optional (0, N)                        |
|     "msgCode":      | String                     | Required                               |
|     "msgValues":[]  | Collection [String]        | Optional                               |
|     "msgText":      | String                     | Optional                               |
|     }]}             |                            |                                        |
| "data":{            |                            | Optional (0,1)                         |
|   "category":       | Category item              | Required (1,1)                         |
|   "id":             | String                     | Required                               |
|   "name":           | String                     | Required                               |
|   "parentId":       | String                     | Required                               |
|   "description":    | String                     | Optional                               |
|   "description":    | String                     | Optional                               |
| }]                  |                            |                                        |
|}                    |                            |                                        |

### 1.2. Create Category Operation Request
