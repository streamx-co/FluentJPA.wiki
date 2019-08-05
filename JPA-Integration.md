* JPA assumes that once the model is mapped, the user fully abstracts the database and works on Java classes level only. FluentJPA fully follows this concept. It reads all the JPA mapping annotations and generates correct Table and Column names, join associations, etc.
    For example, given 2 entities `Employee` and `Department` and a query like this:

    ```java
    FluentQuery query = FluentJPA.SQL((Employee e, Department d) -> {

        SELECT(e.getLastName(), d.getName());       // correct column names are generated
        FROM(e).JOIN(d).ON(e.getDepartment() == d); // correct JOIN condition is generated

    });
    ```

    > FluentJPA is JPA join-aware, so an expression like `e.getDepartment() == d` is perfectly legal and works as expected.

* When the `FluentQuery` instance is created, the next step is creating a JPA Query and executing it:

    ```java
    query.createQuery(entityManager, <X>.class).getResultList(); // or getSingleResult()
                                                                 // or executeUpdate()
    ```

    Since FluentJPA works via JPA pipeline (under the hood it calls [entityManager.createNativeQuery](https://docs.oracle.com/javaee/7/api/javax/persistence/EntityManager.html#createNativeQuery-java.lang.String-java.lang.Class-)), it's fully integrated with it (configuration, synchronization, transaction, etc). Also, returned entities enter the persistence context (as read-only). See [[Returning Results]] for more details.

> **Note**, most of common SQL syntax is probably familiar, but in case of any doubt, use your database vendor documentation. FluentJPA declares SQL API according to the standard, and if your vendor does not implement some functionality, using it will fail in runtime.  
> FluentJPA does not perform any logical validation of the statements you write. Much like Java compiler transforms Java to byte code as is, FluentJPA translates this byte code to SQL.
