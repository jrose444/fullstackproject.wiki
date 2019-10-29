| Name |        Data Type | Details  | 
|------               |------------   |----------   |---|----|
|  USER               |  string       | .  unique        |  
|  id |               |  integer      | unique, indexed  
|  email              |  string       | unique         |   
|  password digest    |  string        | unique          |   
|  session token      |  string         | unique         |    


| Name |        Data Type | Details  | 
|------               |------------   |----------   |---|----|
|  Post               |  string       | .  index        |  
|  id |               |  integer      | unique, indexed  
|  author_id             |  integer       | unique         |   
  