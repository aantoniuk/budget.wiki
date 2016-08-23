# REST API Interface

## 1. Category Operations

### 1.1. GET Category Operation 

#### 1.1.1. GET Category Operation Request
This operation is used to retrieve the details of a Category object/entity

| Operation Name | Verb  | Uri               |
|:-------------- |:------| ------------------|
| getCategory    | GET   | /categories/\<id\>|

#### 1.1.2. GET Category Operation Response Parameters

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

#### 1.2.2. QUERY Categories Operation Response Parameters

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
| }}                  |                            |                                        |

### 1.3. CREATE Category Operation 

#### 1.3.1. CREATE Category Operation Request
This operation is used to create new Category object/entity

| Operation Name    | Verb  | Uri               |
|:------------------|:------| ------------------|
| createCategory    | POST  | /categories       |

#### 1.3.2. CREATE Category Operation Request Parameters

| Attribute           | Type                       | Notes                                  |
|:--------------------|:---------------------------|:---------------------------------------|
| "category":{        | Category Item              | Required (1, 1)                        |
|   "name":           | String                     | Required                               |
|   "description":    | String                     | Optional                               |
|   "parentId":       | String                     | Optional                               |
|  }                  |                            |                                        |

#### 1.3.3. CREATE Category Operation Response Parameters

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
|     "parentId":     | String                     | Optional                               |
|     "description":  | String                     | Optional                               |
|   }                 |                            |                                        |
| }}                  |                            |                                        |

### 1.4. DELETE Category Operation 

#### 1.4.1. DELETE Category Operation Request
This operation is used to delete existed Category object/entity

| Operation Name    | Verb    | Uri               |
|:------------------|:--------| ------------------|
| deleteCategory    | DELETE  | /categories/\<id\>|

#### 1.4.2. DELETE Category Operation Response Parameters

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
|     "parentId":     | String                     | Optional                               |
|     "description":  | String                     | Optional                               |
|   }                 |                            |                                        |
| }}                  |                            |                                        |

### 1.5. UPDATE Category Operation 

#### 1.5.1. UPDATE Category Operation Request
This operation is used to update parameters of a Category object/entity

| Operation Name | Verb  | Uri               |
|:-------------- |:------| ------------------|
| updateCategory | PUT   | /categories/\<id\>|

#### 1.5.2. UPDATE Category Operation Response Parameters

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

## 2. Currency Operations

### 2.1. GET Currency Operation 

#### 2.1.1. GET Currency Operation Request
This operation is used to retrieve the details of a Currency object/entity

| Operation Name | Verb  | Uri               |
|:-------------- |:------| ------------------|
| getCurrency    | GET   | /currencies/\<id\>|

#### 2.1.2. GET Currency Operation Response Parameters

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
|   "currency":{      | Currency item              | Required (1,1)                         |
|     "id":           | String                     | Required                               |
|     "name":         | String                     | Required                               |
|     "abbr":         | String                     | Required                               |
|     "flagId":       | String                     | Required                               |
|  }                  |                            |                                        |
| }}                  |                            |                                        |

### 2.2. QUERY Currencies Operation 

#### 2.2.1. QUERY Currencies Operation Request
This operation is used to retrieve a list of Curreny objects/entities

| Operation Name | Verb  | Uri               |
|:-------------- |:------| ------------------|
| getCurrencies  | GET   | /currences        |

#### 2.2.2. QUERY Currencies Operation Response Parameters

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
|   "currencies":[{   | Collection [currencies]    | Required (1,N)                         |
|     "id":           | String                     | Required                               |
|     "name":         | String                     | Required                               |
|     "abbr":         | String                     | Required                               |
|     "flagId":       | String                     | Required                               |
|   }]                |                            |                                        |
| }}                  |                            |                                        |

### 2.3. CREATE Currency Operation 

#### 2.3.1. CREATE Currency Operation Request
This operation is used to create new Currency object/entity

| Operation Name    | Verb  | Uri               |
|:------------------|:------| ------------------|
| createCurrency    | POST  | /currencies       |

#### 2.3.2. CREATE Currency Operation Request Parameters

| Attribute           | Type                       | Notes                                  |
|:--------------------|:---------------------------|:---------------------------------------|
| "currency":{        | Currency Item              | Required (1, 1)                        |
|     "name":         | String                     | Required                               |
|     "abbr":         | String                     | Required                               |
|     "flagId":       | String                     | Required                               |
|  }                  |                            |                                        |

#### 2.3.3. CREATE Currency Operation Response Parameters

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
|   "currency":{      | Currency item              | Required (1,1)                         |
|     "id":           | String                     | Required                               |
|     "name":         | String                     | Required                               |
|     "abbr":         | String                     | Required                               |
|     "flagId":       | String                     | Required                               |
|   }                 |                            |                                        |
| }}                  |                            |                                        |

### 2.4. DELETE Currency Operation 

#### 2.4.1. DELETE Currency Operation Request
This operation is used to delete existed Currency object/entity

| Operation Name    | Verb    | Uri               |
|:------------------|:--------| ------------------|
| deleteCurrency    | DELETE  | /currencies/\<id\>|

#### 1.4.2. DELETE Currency  Operation Response Parameters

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
|   "currency":{      | Currency item              | Required (1,1)                         |
|     "id":           | String                     | Required                               |
|     "name":         | String                     | Required                               |
|     "abbr":         | String                     | Required                               |
|     "flagId":       | String                     | Required                               |
|   }                 |                            |                                        |
| }}                  |                            |                                        |

### 2.5. UPDATE Currency Operation 

#### 2.5.1. UPDATE Currency Operation Request
This operation is used to update parameters of a Currency object/entity

| Operation Name | Verb  | Uri               |
|:-------------- |:------| ------------------|
| updateCurrency | PUT   | /currencies/\<id\>|

#### 1.5.2. UPDATE Currency Operation Response Parameters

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
|   "currency":{      | Currency item              | Required (1,1)                         |
|     "id":           | String                     | Required                               |
|     "name":         | String                     | Required                               |
|     "abbr":         | String                     | Required                               |
|     "flagId":       | String                     | Required                               |
|  }                  |                            |                                        |
| }}                  |                            |                                        |
