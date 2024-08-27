Welcome to the wiki for GoooQo!

## Quick Start


### Table and Data

| id | username | password | email        | mobile      | nickname | memo | valid |
|----|----------|----------|--------------|-------------|----------|------|-------|
| 1  | f0rb     | 123456   | f0rb@163.com | 18888888881 | test1    |      | true  |
| 2  | user2    | 123456   | test2@qq.com | 18888888882 | test2    |      | false |
| 3  | user3    | 123456   | test3@qq.com | 18888888883 | test3    | memo | true  |
| 4  | user4    | 123456   | test4@qq.com | 18888888884 | test4    |      | true  |

### Objects

Define `UserEntity` corresponding table `t_user` and `UserQuery` for building query clauses.

```go
package main

import (
	"github.com/doytowin/goooqo"
)

type UserEntity struct {
	goooqo.Int64Id
	Username *string `json:"username,omitempty"`
	Email    *string `json:"email,omitempty"`
	Mobile   *string `json:"mobile,omitempty"`
	Nickname *string `json:"nickname,omitempty"`
	Memo     *string `json:"memo,omitempty"`
	Valid    *bool   `json:"valid,omitempty"`
}

func (u UserEntity) GetTableName() string {
	return "t_user"
}

type UserQuery struct {
	goooqo.PageQuery
	IdGt         *int
	IdIn         *[]int
	EmailContain *string
	MemoNull     *bool
}
```

Connect Database and create transaction manager:
```go
db := rdb.Connect("local.properties")
defer rdb.Disconnect(db)
tm := rdb.NewTransactionManager(db)
```

Build data access module
```go
userDataAccess := rdb.NewTxDataAccess[UserEntity](tm)
```

Invoke the Query method to execute a query:
```
userQuery := UserQuery{EmailContain: core.PStr("test"), MemoNull: core.PBool(true)}
users, _ := userDataAccess.Query(context.Background(), &userQuery)
```
This will execute the following SQL:
```sql
SELECT id, username, email, mobile, nickname, memo, valid FROM t_user WHERE email LIKE ? AND memo IS NULL
```

