| 📋        | `Users`                         | Data Type            |
| --------- | ------------------------------- | -------------------- |
| **PK**    | **id**                          | **serial**           |
|           | username                        | varchar(20), unique, not null  |
|           | email                           | varchar(50), unique, not null |
|           | firstName                       | varchar(50), not null|
|           | lastName                        | varchar(50), not null|                        
|           | passwordHash                    | varchar(255)         |
|           | createdAt                       | timestampz           |
|           | updatedAt                       | timestampz           |

| 📋        | `Countries`                     | Data Type             |
| --------- | ------------------------------- | --------------------  |
| **PK**    | **id**                          | **serial**            |
|           | name                            | varchar(50), unique, not null| 
|           | description                     | text, not null        | 
|           | createdAt                       | timestampz            |
|           | updatedAt                       | timestampz            |


| 📋        | `Regions`                       | Data Type             |
| --------- | ------------------------------- | --------------------  |
| **PK**    | **id**                          | **serial**            |
|           | name                            | varchar(50), not null | 
|           | description                     | text , not null       |
|           | createdAt                       | timestampz            |
|           | updatedAt                       | timestampz            | 
| **FK**    | countryId                       | integer, not null     |


| 📋        | `Articles`                       | Data Type             |
| --------- | ------------------------------- | --------------------  |
| **PK**    | **id**                          | **serial**            |
| **FK**    | regionId                        | integer, not null     |
| **FK**    | userId                          | integer, not null     |
|           | description                     | text, not null        |
|           | title                           | varchar(50), not null |
|           | createdAt                       | timestampz            |
|           | updatedAt                       | timestampz            |

| 📋        | `Lists`                         | Data Type             |
| --------- | ------------------------------- | --------------------  |
| **PK**    | **id**                          | **serial**            |
| **FK**    | userId                          | integer, not null     |
|           | name                            | varchar(50), not null |
|           | createdAt                       | timestampz            |
|           | updatedAt                       | timestampz            |

| 📋        | `ListRegions`                   | Data Type             |
| --------- | ------------------------------- | --------------------  |
| **PK**    | **id**                          | **serial**            |
| **FK**    | regionId                        | integer, not null     |
| **FK**    | listId                          | integer, not null     |
|           | createdAt                       | timestampz            |
|           | updatedAt                       | timestampz            |



