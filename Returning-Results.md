## Entity - SQL result set mapping

SQL query always returns a result set. Each result set has 0-N rows with same columns. When we write an SQL expression, we manipulate columns and filter (or combine) rows.

Let's look on the following code:

```java
FluentQuery query = FluentJPA.SQL(() -> {

    ProductModel productModel = subQuery((ProductModel model) -> {
        SELECT(model);
        FROM(model);
    });
});
```

It's clear that `subQuery()` above may return multiple rows, but we cast the result to a single ProductModel "instance". This is required to be able to access *result set* columns in the same way as native SQL would do it. Had we wrote this:

```java
FluentQuery query = FluentJPA.SQL(() -> {

    ProductModel productModel = subQuery((ProductModel model) -> {
        SELECT(model);
        FROM(model);
    });

    // SELECT/FROM a single instance!
    SELECT(productModel);
    FROM(productModel);
});

//and then a List is returned
List<ProductModel> productModels = query.
                                   createQuery(em, ProductModel.class).getResultList();
```

Note, we `SELECT()` from an instance, but the result is a `List<>`.

> **Conclusion**: inside a query we use a <u>*single*</u> entity to represent the entire <u>*result set*</u>.  
> It's important to say that this approach is invented by JPA and JPQL works this way.

## [Entities & Tuples](Entities-&-Tuples)

When a [DTO projection](https://vladmihalcea.com/the-best-way-to-map-a-projection-query-to-a-dto-with-jpa-and-hibernate/) is returned, we need a new type. See [Entities & Tuples](Entities-&-Tuples) for best practices to declare a new type.

> **Note**, DTO projection can be also a result of a sub query!

## Java Collection and `IN` operator

Let's recall the `IN` operator in SQL:

```SQL
<column> IN <(SELECT ... FROM ...)>
```

We just argued that `SELECT ... FROM ...` maps to an entity type, but to be used in `IN`, the `SELECT` above must select only a single column. In other words we need a projection of that one column from the entity. And in Java this projection maps very well to `Collection` type. FluentJPA offers a ready to use [[function|Library#collect]] to create the projection and write the code like this:

```java
collect(productModel, productModel.getType()).contains(...);
```
