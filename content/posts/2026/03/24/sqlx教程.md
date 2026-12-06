---
title: "Sqlx"
date: 2026-03-24T12:07:48+08:00
draft: true
---

#  连接数据库

```rust
let _ = dotenvy::dotenv();
tracing_subscriber::fmt::init();

let mut conn = sqlx::PgConnection::connect(
	// `env::var()` doesn't include the variable name in the error.
	&dotenvy::var("DATABASE_URL").wrap_err("DATABASE_URL must be set")?,
)
.await
.wrap_err("could not connect to database")?;

```
像Pg这样的数据库，推荐使用连接池，当然，为了全局唯一，要定义一个AppState，把它放进去。
```rust
let pool = PgPool::connect(&env::var("DATABASE_URL")?).await?;
```

# 查询

有两种，一种是普通的查询，别一种是Compile-time verification ，也就是在编译期间做校验的，这需要在编译的时候连接数据库。

我喜欢第一种了，因为我用mac开发，要用docker 编译和部署。我不喜欢编译的时候还要连接数据库，使用DevOps工具链会非常麻烦。

```rust

```

The `Query` type returned from `sqlx::query` will return `Row<'conn>` from the database. Column values can be accessed by ordinal or by name with `row.get()`. As the `Row` retains an immutable borrow on the connection, only one `Row` may exist at a time.

The `fetch` query finalizer returns a stream-like type that iterates through the rows in the result sets.

```rust
// provides `try_next`
use futures_util::TryStreamExt;
// provides `try_get`
use sqlx::Row;

let mut rows = sqlx::query("SELECT * FROM users WHERE email = ?")
    .bind(email)
    .fetch(&mut conn);

while let Some(row) = rows.try_next().await? {
    // map the row into a user-defined domain type
    let email: &str = row.try_get("email")?;
}
```

To assist with mapping the row into a domain type, one of two idioms may be used:

```rust
let mut stream = sqlx::query("SELECT * FROM users")
    .map(|row: PgRow| {
        // map the row into a user-defined domain type
    })
    .fetch(&mut conn);
```


sqlx虽然不是ORM，但是它也支持把查询结果映射到一个struct。真是挺好用的。
```rust
#[derive(sqlx::FromRow)]
struct User { name: String, id: i64 }

let mut stream = sqlx::query_as::<_, User>("SELECT * FROM users WHERE email = ? OR name = ?")
    .bind(user_email)
    .bind(user_name)
    .fetch(&mut conn);
```

Instead of a stream of results, we can use `fetch_one` or `fetch_optional` to request one required or optional result from the database.


# 事务

```rust

//显式提交commit
async fn commit_example(
    pool: &sqlx::PgPool,
    test_id: i64,
) -> Result<(), Box<dyn std::error::Error>> {
    let mut transaction = pool.begin().await?;

    insert_and_verify(&mut transaction, test_id).await?;

    transaction.commit().await?;

    Ok(())
}

//隐式rollback
async fn implicit_rollback_example(
    pool: &sqlx::PgPool,
    test_id: i64,
) -> Result<(), Box<dyn std::error::Error>> {
    let mut transaction = pool.begin().await?;

    insert_and_verify(&mut transaction, test_id).await?;

    // no explicit rollback here but the transaction object is dropped at the end of the scope
    Ok(())
}

//显式rollback
async fn explicit_rollback_example(
    pool: &sqlx::PgPool,
    test_id: i64,
) -> Result<(), Box<dyn std::error::Error>> {
    let mut transaction = pool.begin().await?;

    insert_and_verify(&mut transaction, test_id).await?;

    transaction.rollback().await?;

    Ok(())
}

```




# 其它
## 推荐使用的crate
sqlx有它推荐的crate，其实之所以有这个，是因为rust的标准库真的少了很多东西。这一点真应该学习一下Golang。

https://github.com/launchbadge/sqlx/tree/main/examples/postgres/preferred-crates
