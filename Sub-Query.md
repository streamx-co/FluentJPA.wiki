<!--
One of the most comprehensive summaries of sub-query use cases is provided in [MySQL docs](https://dev.mysql.com/doc/refman/8.0/en/subqueries.html). In simple words it's a query inside a query. And the outer query can use the results of the inner one.

In FluentJPA sub-query is created by calling `subQuery()` *directive*. `subQuery()` directive behaves similarly to [`FluentJPA.SQL()`](Concept), just `FluentJPA.SQL()` is the "root". `subQuery()` can be nested within another `subQuery()` unfinitely.

We will explain the `subQuery()` usage by going side-by-side with [postgresqltutorial's sub-query tutorial](http://www.postgresqltutorial.com/postgresql-subquery/). FluentJPA queries will be given in the same order as their SQL appears in the tutorial.

## Introduction to sub query
-->
There are many SQL tutorials out there. They make a good job reviewing SQL from the very basic to advanced functionality. We have chosen one of such [tutorials](http://www.postgresqltutorial.com) and wrote most interesting SQL samples from there in FluentJPA (skipping repeating stuff). So we suggest to open the original tutorial side-by-side and compare. Each topic below is a link to the relevant tutorial page; search the label above the sample. Have fun comparing!
> JPA mappings (Model) is declared [here](PGTutorial-Model).

## [PostgreSQL Subquery](http://www.postgresqltutorial.com/postgresql-subquery/)

### Average rental rate

```java
FluentJPA.SQL((Film film) -> {

    SELECT(AVG(film.getRentalRate()));
    FROM(film);
});
```

with use of the [Library](Library#pick), the same can be written in one line:

```java
FluentJPA.SQL((Film film) -> {

    // pick is a builtin function that SELECTs expression from given table
    // and returns the result as a scalar
    pick(film, AVG(film.getRentalRate()));
});
```

### Films whose rental rate is higher than the average rental rate

```java
FluentJPA.SQL((Film film) -> {

    SELECT(film);
    FROM(film);
    WHERE(film.getRentalRate() > 2.98);
});
```

### Let's combine the two queries together

```java
FluentJPA.SQL((Film film) -> {

    // To create a sub query we call subQuery()
    // The result is casted to what we need
    float avgRentalRate = subQuery(() -> {
        SELECT(AVG(film.getRentalRate()));
        FROM(film);
    });

    SELECT(film);
    FROM(film);
    WHERE(film.getRentalRate() > avgRentalRate);
});
```

### Same with `pick()`

```java
FluentJPA.SQL((Film film) -> {

    SELECT(film);
    FROM(film);
    WHERE(film.getRentalRate() > pick(film, AVG(film.getRentalRate())));
});
```

> In scalar context `pick()` makes the code clear and concise

## Sub query with IN operator

### Films that have the returned date between *2005-05-29* and *2005-05-30*

```java
FluentJPA.SQL((Inventory inv,
               Rental rental) -> {

    SELECT(inv);
    FROM(inv).JOIN(rental).ON(rental.getInventory() == inv);
    WHERE(BETWEEN(rental.getReturnDate(), DATE.literal("2005-05-29"), 
                                          DATE.literal("2005-05-30")));
});
```

### In practice the dates would be parameterized. Also let's refactor and extract the query to a function

```java
public List<X> myMethod(Date from, Date to) {

    FluentJPA.SQL(() -> {

        Inventory returned = inventoryReturnedBetweenDates(from, to);
    });
    ...
}

// why is Inventory the return type? Because Inventory columns are SELECTed!
private static Inventory inventoryReturnedBetweenDates(Date from,
                                                       Date to) {
    return subQuery((Inventory inv,
                     Rental rental) -> {
        // since inv is an entity, FluentJPA translates SELECT(inv) to SELECT inv.*
        SELECT(inv);
        FROM(inv).JOIN(rental).ON(rental.getInventory() == inv);
        WHERE(BETWEEN(rental.getReturnDate(), from, to));
    });
}
```

### Lets use our brand new function in the `WHERE` clause

To use Inventory in the `IN` context, we need to *project* it to film_id:

```java
FluentJPA.SQL(() -> {

    Inventory returned = inventoryReturnedBetweenDates(from, to);

    // in Java, projection of a single field is abstracted as a Collection
    Collection<Integer> filmIds = subQuery(() -> {
        SELECT(returned.getFilm().getId());
        FROM(returned);
    });
});
```

Projection is a so common operation, FluentJPA provides it builtin by `collect()` [Library method](Library#collect). So we can write:

```java
FluentJPA.SQL((Film film) -> {

    Inventory returned = inventoryReturnedBetweenDates(from, to);

    SELECT(film);
    FROM(film);
    WHERE(IN(film.getId(), collect(returned, returned.getFilm().getId())));
    //                     ^^^^^^^- returns a ready to use projection as a Java Collection
});
```

... but `IN` is semantically `Collection.contains` in Java. To make the usage "fluent", FluentJPA maps `Collection.contains` to `IN`.
Finally we have:

```java
FluentJPA.SQL((Film film) -> {

    Inventory returned = inventoryReturnedBetweenDates(from, to);

    // another shortcut from Library. Same as SELECT(film); FROM(film);
    selectAll(film);

    // collect().contains() with full compile time type safety
    WHERE(collect(returned, returned.getFilm().getId()).contains(film.getId()));
});

private static Inventory inventoryReturnedBetweenDates(Date from,
                                                       Date to) {
    return subQuery((Inventory inv,
                     Rental rental) -> {
        SELECT(inv);
        FROM(inv).JOIN(rental).ON(rental.getInventory() == inv);
        WHERE(BETWEEN(rental.getReturnDate(), from, to));
    });
}
```

## Sub query with EXISTS operator

### Of course the simplest way to implement the requirement is without *EXISTS*

```java
FluentJPA.SQL((Customer customer,
               Payment payment) -> {

    SELECT(customer.getFirstName(), customer.getLastName());
    FROM(customer);
    WHERE(collect(payment, payment.getCustomer().getId()).contains(customer.getId()));
});
```

### Let's do it the *EXISTS* way as an exercise

```java
FluentJPA.SQL((Customer customer) -> {

    SELECT(customer.getFirstName(), customer.getLastName());
    FROM(customer);
    WHERE(EXISTS(customerPayments(customer)));
});

private static Payment customerPayments(Customer customer) {
    return subQuery((Payment payment) -> {

        selectAll(payment);
        WHERE(payment.getCustomer() == customer);
    });
}
```
