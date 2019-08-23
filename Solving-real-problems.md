Answering Lukas Eder [Reddit question](https://www.reddit.com/r/java/comments/ctu53m/fluentjpa_provides_fluent_api_for_writing/exr9g1t?utm_source=share&utm_medium=web2x): What are the benefits of FluentJPA over existing technologies? What problems does it solve?

May be an example worth a thousand words. [Last year](https://youtu.be/XaC1rQZ_LKs) and [2 years ago](https://www.youtube.com/watch?v=wTPGW1PNy_Y) Lukas Eder has been laughing at the Devoxx stage on a poor Java developer. The developer was given a task of developing a query and enhancing it over time. Then he compared efforts of a SQL developer that received the same task and a Java developer. Below is what the SQL developer had to do:

```SQL
-- 1st query
SELECT title, payment_date, SUM(amount)
FROM film
JOIN inventory USING (film_id)
JOIN rental USING (inventory_id)
JOIN payment USING (rental_id)
GROUP BY film_id, payment_date
ORDER BY title, payment_date;

-- 2nd query
SELECT title, store_id, payment_date, SUM(amount)
FROM film
JOIN inventory USING (film_id)
JOIN rental USING (inventory_id)
JOIN payment USING (rental_id)
GROUP BY film_id, store_id, payment_date
ORDER BY title, store_id, payment_date;

-- 3rd query
SELECT title, store_id, payment_date,
    SUM(SUM(amount)) OVER (
        PARTITION BY title, store_id
        ORDER BY payment_date
    )
FROM film
JOIN inventory USING (film_id)
JOIN rental USING (inventory_id)
JOIN payment USING (rental_id)
GROUP BY film_id, store_id, payment_date
ORDER BY title, store_id, payment_date
```

And he showed that a Java developer has to work *very* hard to implement the same in Java. With FluentJPA, using the **same objects**, Java developer had in the Lukas' case, <u>without any additional step or changing a single line of existing code</u>, Java developer would write the following code (producing same result SQL developer has):

```java
// 1st query
SELECT(film.getTitle(), payment.getPaymentDate(), SUM(payment.getAmount()));
FROM(film).JOIN(inventory)
        .ON(film == inventory.getFilm())
        .JOIN(rental)
        .ON(rental.getInventory() == inventory)
        .JOIN(payment)
        .ON(rental == payment.getRental());
GROUP(BY(film.getId()), BY(payment.getPaymentDate()));
ORDER(BY(film.getTitle()), BY(payment.getPaymentDate()));

// 2nd query
SELECT(film.getTitle(), inventory.getStore().getId(), payment.getPaymentDate(),
                                                      SUM(payment.getAmount()));
FROM(film).JOIN(inventory)
        .ON(film == inventory.getFilm())
        .JOIN(rental)
        .ON(rental.getInventory() == inventory)
        .JOIN(payment)
        .ON(rental == payment.getRental());
GROUP(BY(film.getId()), BY(inventory.getStore().getId()), BY(payment.getPaymentDate()));
ORDER(BY(film.getTitle()), BY(inventory.getStore().getId()), BY(payment.getPaymentDate()));


// 3rd query
Float sum = aggregateBy(SUM(SUM(payment.getAmount())))
        .OVER(PARTITION(BY(film.getTitle()), BY(inventory.getStore().getId()))
        .ORDER(BY(payment.getPaymentDate())));

SELECT(film.getTitle(), inventory.getStore().getId(), payment.getPaymentDate(), sum);
FROM(film).JOIN(inventory)
        .ON(film == inventory.getFilm())
        .JOIN(rental)
        .ON(rental.getInventory() == inventory)
        .JOIN(payment)
        .ON(rental == payment.getRental());
GROUP(BY(film.getId()), BY(inventory.getStore().getId()), BY(payment.getPaymentDate()));
ORDER(BY(film.getTitle()), BY(inventory.getStore().getId()), BY(payment.getPaymentDate()));
```

Same effort the SQL developer has! I added this code to unit tests for FluentJPA, so you may examine the actual working code. Follow [this link](https://github.com/streamx-co/FluentJPA/blob/master/src/test/java/co/streamx/fluent/JPA/PGTutorial.java) and search for Lukas.
