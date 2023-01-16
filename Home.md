## Get Back in Control of Your SQL with JPA

FluentJPA is a Language Integrated Query (LINQ) technology for relational (SQL) databases and JPA. It allows you to use Java to write strongly typed queries by directly integrating into the language.

## How does FluentJPA integrate into Java?

At first glance, it seems that we need a hook in the Java compiler. But in fact, we have full access to the compiled bytecode, which has all the necessary "knowledge". This is how FluentJPA does its magic - it reads the bytecode and translates it into SQL.

As a result, the integration is full, and FluentJPA supports all Java language constructs, including functions, variables, etc - anything the compiler can compile and also makes sense in the SQL context. See [[Java Language Support]] for details.

## We already have JPA, JPA repositories and other technologies

> FluentJPA seeks to complement JPA where the developer wants to gain control over SQL

If ORM aims to solve the problem of mapping the database schema into the Java object model; FluentJPA aims to allow writing SQL queries in Java using this object model. FluentJPA declares SQL clauses (like `SELECT`, `FROM`, `WHERE`) as first class Java methods, so the queries are visually similar:

```java
// Java
FluentJPA.SQL((Person p) -> {
    SELECT(p);
    FROM(p);
    WHERE(p.getName() == name);
});
```

```SQL
-- SQL
SELECT t0.*
FROM PERSON_TABLE t0
WHERE (t0.name = ?)
```

As a result, using FluentJPA you can write SQL without loss of type safety, intellisense, refactoring.

## JPA Integration

FluentJPA reads JPA annotations to map entities to SQL table names and properties to column names. Then it uses JPA native query for execution. As a result the solution integrates with JPA pipeline and transactions, calls to JPA and FluentJPA can be mixed freely giving the correct results.

## SQL Support

FluentJPA supports the entire **modern** SQL [DML](https://en.wikipedia.org/wiki/Data_manipulation_language) standard. In addition to SQL-92, where JPQL lives, FluentJPA supports [SQL-99 Common Table Expressions](https://github.com/streamx-co/FluentJPA/wiki/Common-Table-Expressions) (`WITH` clause), [SQL-2003 Window Functions](https://github.com/streamx-co/FluentJPA/wiki/Window-Functions) (`OVER` clause), [SQL-2003 MERGE](https://github.com/streamx-co/FluentJPA/wiki/MERGE) (`UPSERT` clause), [Dynamic Queries](https://github.com/streamx-co/FluentJPA/wiki/Dynamic-Queries) without [Criteria API](https://en.wikibooks.org/wiki/Java_Persistence/Criteria) and many, many more.

FluentJPA also supports proprietary SQL extensions provided by the 4 most popular databases, see [[static imports|Setup#static-imports]]. Follow links in **Basic/Advanced SQL DML Statements** from the sidebar to see examples.

* All functions mapped to SQL counterparts follow SQL naming convention - capitals with underscores as delimiters. As a result your code looks like SQL, but *is* Java with intellisense and compiler validation!
* All helper functions follow standard Java naming convention. They are either [[Library]] methods or [[Directives]].

<!-- ## Is it same as [Microsoft LINQ](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/)?

Both technologies let write queries in the platform language (Java, C#) in the most natural way, benefit from intellisense, refactoring and type safety.

But there are also fundamental differences:

- MS LINQ is not similar to SQL, approach that has its pluses and minuses.

-->

## FluentJPA.SQL()

This is an "entry-point" method to the FluentJPA. It accepts a Java lambda and translates it to SQL query. There are few conventions:

* Lambda parameters must be entity types. This way we **declare** the *table references* to be used in this query. Like in SQL, if there is a self join, there will be 2 parameters of the same entity type. For example:

  ```java
  FluentQuery query = FluentJPA.SQL((Staff emp,
                                     Staff manager,
                                     Store store) -> {
      // returns store name, employee first name and its manager first name
      // ordered by store and manager
      SELECT(store.getName(), emp.getFirstName(), manager.getFirstName());
      FROM(emp).JOIN(manager).ON(emp.getManager() == manager)
               .JOIN(store).ON(emp.getStore() == store);
      ORDER(BY(emp.getStore()), BY(emp.getManager()));

  });
  ```

  > * In Java entity represents SQL Table or more generally a *column set*
  > * Having entities as parameters makes clear which tables this query works on
  <!-- > * Of course you never need to call this lambda - you only pass it to FluentJPA
  When FluentJPA encounters a parameter it reads its JPA mappings and if not found throws an exception -->

* Every time, where SQL expects a table reference (e.g. `FROM`), an entity should be passed. FluentJPA will read the required Table information via JPA annotations.

* FluentJPA translates Lambda's body SQL clauses (written in Java) in the same order as they appear. Thus the content of the sample above is translated to exactly 3 lines:

  ```sql
  SELECT t2.store_name, t0.first_name, t1.first_name
  FROM staffs AS t0 INNER JOIN staffs AS t1 ON (t0.manager_id = t1.staff_id) INNER JOIN stores AS t2 ON (t0.store_id = t2.store_id)
  ORDER BY t0.store_id, t0.manager_id
  ```

* Finally, call `FluentQuery.createQuery()` to get a standard JPA Query instance (see [[JPA Integration]] for details):

  ```java
  TypedQuery<X> typedQuery = query.createQuery(entityManager, <X>.class);
  // execute the query
  typedQuery.getResultList(); // or getSingleResult() / executeUpdate()
  ```
<!-- 
## How does it work?

* Translation: FluentJPA reads the Java Byte Code from the .class files in runtime and translates it to SQL.
* SQL mapping: FluentJPA looks for special annotations on the methods. If found, it generates SQL-style "method call" for them. See [[Extensibility]] for more details.

> FluentJPA lets you create SQL with the same coding quality standards as rest of your code!
 -->