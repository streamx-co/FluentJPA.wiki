FluentJPA exposes several special methods to close semantic gaps between Java and SQL. They are intened to be used in the context of SQL Lambda.

* **aggregateBy**: entry point for [[Aggregate Expressions]]
* **alias**: creates a column or table alias. See [[detailed description|#alias]]

## Alias

### Column Aliases

Column aliases are required for mapping the query results to the entities. (FluentJPA reads JPA annotations of the entity fields and matches them with the returned columns aliases). Aliasing is not always required. See examples:

```java
FluentQuery query = FluentJPA.SQL((Product p) -> {

    // the standard Product's column names will return
    // we can safely map the result to Product entity
    // no need to "re-map"
    SELECT(p);
    ...

    // the columns will be aliased as the corresponding fields.
    // in case of COUNT, it's vendor specific.
    // Need to alias!
    SELECT(p.getId(), p.getName(), COUNT(...));
    ...
}
```

#### How to use?

```java
// Tuple we want to return
@Tuple
@Getter
public static class CTECategoryCounts {
    private int categoryId;
    private String categoryName;
    private int productCount;
}

...

// aliasing
Integer catId = alias(cat.getId(), CTECategoryCounts::getCategoryId);
String catName = alias(cat.getName(), CTECategoryCounts::getCategoryName);
Integer productCount = alias(COUNT(), CTECategoryCounts::getProductCount);

// now you can use the alias in the same places as in SQL
SELECT(catId, catName, productCount);
...
WHERE(productCount > 45);
...
GROUP(BY(catId), BY(catName));
```

### Table Alias

Is not required in FluentJPA since variable correlation is performed by variable names in Java. Affects the produced SQL only and is auto-generated if not specified.
> **Note**, that if you specify a table alias, it's you responsibility to ensure there is no clashes.
