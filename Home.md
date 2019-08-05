## Purpose

FluentJPA provides fluent API for writing type-safe Object Oriented SQL queries in Java on top of JPA. Follow links from the sidebar to see examples.

## SQL "library"

To let you, a Java developer, write SQL in Java, SQL "API" must be declared in Java. We did that using Java [static functions](Setup#static-imports). As a result you enjoy the intellisense and compiler validation for the entire SQL! Function names always follow SQL names (UPPERCASE) and spaces are replaced with `_`. Most of common SQL syntax is probably familiar, but in case of any doubt, use your database vendor documentation. FluentJPA declares SQL API according to the standard, if your vendor does not implement some functionality, using it will fail in runtime.  
FluentJPA does not perform any logical validation of the statements you write. Much like Java compiler transforms Java to byte code, FluentJPA translates byte code to SQL and sends to execution.

## `FluentJPA.SQL()`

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
  > * Of course you never need to call this lambda - you only pass it to FluentJPA
  <!-- When FluentJPA encounters a parameter it reads its JPA mappings and if not found throws an exception -->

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

## How does it work?

* Translation: FluentJPA reads the Java Byte Code from the .class files in runtime and translates it to SQL.
* SQL mapping: FluentJPA looks for special annotations on the methods. If found, it generates SQL-style "method call" for them. See [[Extensibility]] for more details.

## SQL Support

FluentSQL declares most of the standard SQL [DML](https://en.wikipedia.org/wiki/Data_manipulation_language) including extensions provided by the 4 most popular databases, see [[static imports|Setup]]. Explore examples of **Basic/Advanced SQL DML Statements** from the sidebar

* All functions mapped to SQL counterparts follow SQL naming convention - capitals with underscores as delimiters.
* All the helper functions follow standard Java naming convention. They are either [[Library]] methods or [[Directives]].

## Java Support

Most of the Java language is supported, see [[Java Language Support]]

> FluentJPA lets you create SQL with the same coding quality standards as rest of your code
