Started in [[Fundamentals]], we continue writing tutorial samples with FluentJPA.

## [PostgreSQL UPDATE](http://www.postgresqltutorial.com/postgresql-update/)

Other basic clauses: [[SELECT|Fundamentals]], [[INSERT]], [[DELETE]]

### update join

```java
FluentQuery query = FluentJPA.SQL((LinkTmp linkTmp,
                                   Link link) -> {

    UPDATE(linkTmp).SET(() -> {
        linkTmp.setRel(link.getRel());
        linkTmp.setDescription(link.getDescription());
        linkTmp.setLastUpdate(link.getLastUpdate());
    });
    FROM(link);
    WHERE(linkTmp.getId() == link.getId());
});
```

## [PostgreSQL UPSERT](http://www.postgresqltutorial.com/postgresql-upsert/)

### use UPDATE clause as the action of the INSERT statement

```java
FluentQuery query = FluentJPA.SQL((Customer cust) -> {

    INSERT().INTO(viewOf(cust, Customer::getName, Customer::getEmail));
    VALUES(row("Microsoft", "hotline@microsoft.com"));
    ON_CONFLICT(Customer::getName).DO_UPDATE().SET(() -> {
        Customer excluded = EXCLUDED();
        cust.setEmail(excluded.getEmail() + ";" + cust.getEmail());
    });
});
```
