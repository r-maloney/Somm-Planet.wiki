![](https://github.com/r-maloney/mypics/blob/main/somm-planet-quickdbd.png)

| `Users`                         | Data Type            | Details             |
| ------------------------------- | -------------------- |-------------------- |
| **id**                          | **serial**           | **PK**, not null  
| username                        | varchar(30)          | unique, not null     |
| email                           | varchar(256)         | unique, not null     |                       
| hashedPassword                  | varchar(60)          | not null             |
| createdAt                       | timestampz           | not null             |
| updatedAt                       | timestampz           | not null             |

| `Countries`                     | Data Type            | Details              |
| ------------------------------- | -------------------- | -------------------- |
| **id**                          | **serial**           | **PK**, not null     |  
| name                            | varchar(50)          | unique, not null     | 
| description                     | text                 |                      |
| createdAt                       | timestampz           | not null             |
| updatedAt                       | timestampz           | not null             |


| `Regions`                       | Data Type            | Details              |
| ------------------------------- | -------------------- | -------------------- |
| **id**                          | serial               | **PK**, not null     |
| name                            | varchar(50)          | not null             |
| description                     | text                 | not null             |
| imgUrl                          | string               |                      |
| createdAt                       | timestampz           | not null             |
| updatedAt                       | timestampz           | not null             |
| countryId                       | integer              | **FK**, not null     |


| `Wines`                         | Data Type             | Details              |
| ------------------------------- | --------------------  | -------------------- |                     
| **id**                          | **serial**            | **PK**               |
| regionId                        | integer               | **FK**, not null     |
| name                            | varchar(50)           | not null             |
| winery                          | varchar(100)          | not null             |
| type                            | varchar(20)           | not null             |
| varietal                        | varchar(100)          | not null             |
| vintage                         | varchar(20)           | not null             |
| description                     | text                  |                      |
| imgUrl                          | string                |                      |
| createdAt                       | timestampz            | not null             |
| updatedAt                       | timestampz            | not null             |



| `Articles`                      | Data Type             | Details              |
| ------------------------------- | --------------------  | -------------------- |  
| **id**                          | **serial**            | **PK**, not null      | 
| regionId                        | integer               | **FK**, not null     |  
| userId                          | integer               | **FK**, not null     |  
| description                     | text                  | not null             |
| imgUrl                          | string                |                      |
| title                           | varchar(100)           | not null             |
| createdAt                       | timestampz            | not null             |
| updatedAt                       | timestampz            | not null             |


| `Lists`                         | Data Type             | Details              |
| ------------------------------- | --------------------  |--------------------  |  
| **id**                          | **serial**            | **PK**, not null     |
| userId                          | integer               | **FK**, not null     |
| name                            | varchar(50)           | not null             |
| createdAt                       | timestampz            | not null             |
| updatedAt                       | timestampz            | not null             |


| `WineLists` (Join)              | Data Type             | Details              |
| ------------------------------- | --------------------  |--------------------  |
| **id**                          | **serial**            | **PK**, not null     |
| wineId                          | integer               | **FK**, not null     |
| listId                          | integer               | **FK**, not null     |
| createdAt                       | timestampz            | not null             |
| updatedAt                       | timestampz            | not null             |



