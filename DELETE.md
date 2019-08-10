Started in [[Fundamentals]], we continue writing tutorial samples with FluentJPA.

## [PostgreSQL DELETE](http://www.postgresqltutorial.com/postgresql-delete/)

Other basic clauses: [[SELECT|Fundamentals]], [[INSERT]], [[UPDATE]]

### `DELETE USING` statement

```java
FluentQuery query = FluentJPA.SQL((LinkTmp linkTmp,
                                   Link link) -> {

    DELETE().FROM(link).USING(linkTmp);
    WHERE(link.getId() == linkTmp.getId());
});
```
