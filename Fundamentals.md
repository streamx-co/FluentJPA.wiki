Since we need to write a tutorial, we decided to not invent the wheel and use an existing one. After all they make a good job reviewing SQL from the very basic to advanced functionality. We have chosen [PostgreSQL tutorial](http://www.postgresqltutorial.com) and wrote most interesting SQL samples from there in FluentJPA (skipping repeating stuff). So we suggest to open the original tutorial side-by-side and compare. Each topic below is a link to the relevant tutorial page; search the label above the sample. Have fun comparing!

> JPA mappings (Model) is declared [here](PGTutorial-Model).

## [PostgreSQL SELECT](http://www.postgresqltutorial.com/postgresql-select/)

Other basic clauses: [[INSERT]], [[UPDATE]], [[DELETE]]

### Using `SELECT` statement to query data from multiple columns

```java
FluentJPA.SQL((Customer customer) -> {

    SELECT(customer.getFirstName(), customer.getLastName(), customer.getEmail());
    FROM(customer);
});
```

### Using `SELECT` statement to query data in all columns of a table

```java
FluentJPA.SQL((Customer customer) -> {

    SELECT(customer);
    FROM(customer);
});
```

### Using `SELECT` statement with expressions

```java
FluentJPA.SQL((Customer customer) -> {

    SELECT(customer.getFirstName() + " " + customer.getLastName(), customer.getEmail());
    FROM(customer);
});
```

### Using `SELECT` statement with  only expressions

```java
FluentJPA.SQL(() -> {

    SELECT(alias(5 * 3, "result"));
});
```

## [PostgreSQL ORDER BY](http://www.postgresqltutorial.com/postgresql-order-by/)

```java
FluentJPA.SQL((Customer customer) -> {

    SELECT(customer.getFirstName(), customer.getLastName());
    FROM(customer);
    ORDER(BY(customer.getFirstName()).ASC(), BY(customer.getLastName()).DESC());
});
```

## [PostgreSQL WHERE](http://www.postgresqltutorial.com/postgresql-where/)

### Using `WHERE` clause with the `BETWEEN` operator

```java
FluentJPA.SQL((Customer customer) -> {

    long nameLength = alias(LENGTH(customer.getFirstName()), "name_length");

    SELECT(customer.getFirstName(), nameLength);
    FROM(customer);
    // String.matches() is mapped to SQL LIKE operator
    WHERE(customer.getFirstName().matches("A%") && BETWEEN(nameLength, 3, 5));
    ORDER(BY(nameLength));
});
```

## [PostgreSQL INNER JOIN](http://www.postgresqltutorial.com/postgresql-inner-join/)

### `INNER JOIN` to join 3 tables

```java
FluentJPA.SQL((Staff staff,
               Payment payment,
               Customer customer) -> {

    // add more columns as needed
    SELECT(customer.getFirstName(), staff.getLastName(), payment.getAmount());
    FROM(customer).JOIN(payment)
            .ON(payment.getCustomer() == customer)
            .JOIN(staff)
            .ON(payment.getStaff() == staff);
});
```

## [PostgreSQL HAVING](http://www.postgresqltutorial.com/postgresql-having/)

### `HAVING`clause to select store that has more than 300 customers

```java
FluentJPA.SQL((Customer customer) -> {

    int customerCount = COUNT(customer.getId());
    Store store = customer.getStore();

    SELECT(store, customerCount);
    FROM(customer);
    GROUP(BY(store));
    HAVING(customerCount > 300);
});
```
