
### Query Struct Example

```go
type UserQuery struct {
    goooqo.PageQuery
    IdGt         *int     // id > ?
    IdIn         *[]int   // id IN (?,?,?)
    EmailContain *string  // email LIKE "%value%"
    MemoNull     *bool    // memo is [NOT] NULL
}
```

### The Field Suffix Mapping Table

| Suffix     | Field Name     | Value   | SQL Condition         | MongoDB Condition                      |
|------------|----------------|---------|-----------------------|----------------------------------------|
| (EMPTY)    | id             | 5       | id = 5                | {"id":5}                               |
| Eq         | idEq           | 5       | id = 5                | {"idEq":5}                             |
| Not        | idNot          | 5       | id != 5               | {"idNot":{"$ne":5}}                    |
| Ne         | idNe           | 5       | id <> 5               | {"idNe":{"$ne":5}}                     |
| Gt         | idGt           | 5       | id > 5                | {"idGt":{"$gt":5}}                     |
| Ge         | idGe           | 5       | id >= 5               | {"idGe":{"$gte":5}}                    |
| Lt         | idLt           | 5       | id < 5                | {"idLt":{"$lt":5}}                     |
| Le         | idLe           | 5       | id <= 5               | {"idLe":{"$lte":5}}                    |
| NotIn      | idNotIn        | [1,2,3] | id NOT IN (1,2,3)     | {"id":{"$nin":[1, 2, 3]}}              |
| In         | idIn           | [1,2,3] | id IN (1,2,3)         | {"id":{"$in":[1, 2, 3]}}               |
| Null       | memoNull       | false   | memo IS NOT NULL      | {"memo":{"\$not":{"$type", 10}}}       |
| Null       | memoNull       | true    | memo IS NULL          | {"memo":{"$type", 10}}                 |
| NotLike    | nameNotLike    | "arg"   | name NOT LIKE '%arg%' | {"name":{"\$not":{"$regex":"arg"}}}    |
| Like       | nameLike       | "arg"   | name LIKE '%arg%'     | {"name":{"$regex":"arg"}}              |
| NotStart   | nameNotStart   | "arg"   | name NOT LIKE 'arg%'  | {"name":{"\$not":{"$regex":"^arg"}}}   |
| Start      | nameStart      | "arg"   | name LIKE 'arg%'      | {"name":{"$regex":"^arg"}}             |
| NotEnd     | nameNotEnd     | "arg"   | name NOT LIKE '%arg'  | {"name":{"\$not":{"\$regex":"arg\$"}}} |
| End        | nameEnd        | "arg"   | name LIKE '%arg'      | {"name":{"\$regex":"arg\$"}}           |
| NotContain | nameNotContain | "arg"   | name NOT LIKE '%arg%’ | {"name":{"\$not":{"$regex":"arg"}}}    |
| Contain    | nameContain    | "arg"   | name LIKE '%arg%’     | {"name":{"$regex":"arg"}}              |
| Rx         | nameRx         | "arg\d" | name REGEXP 'arg\d’   | {"name":{"$regex":"arg\d"}}            |
