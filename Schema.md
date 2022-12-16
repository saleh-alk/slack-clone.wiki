# Users

| column name| datatypes|details| 
|------------|------------|---|
|id   | bigint| not null, primary key  |  
|email  |  string | not null, indexed, unique  |
|username| string | not null, indexed, unique  | 
|password_digest|  string|  not null | 
|session token| string  | not null, indexed, unique |       
|created_at | datetime| not null
|updated_at| datetime| notnull