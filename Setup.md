## Add the following 2 dependencies to your project:

  [![Maven Central](https://img.shields.io/maven-central/v/co.streamx.fluent/fluent-jpa?label=fluent-jpa)](https://search.maven.org/search?q=g:%22co.streamx.fluent%22%20AND%20a:%22fluent-jpa%22) [![Maven Central](https://img.shields.io/maven-central/v/co.streamx.fluent/sql-grammar?label=sql-grammar)](https://search.maven.org/search?q=g:%22co.streamx.fluent%22%20AND%20a:%22sql-grammar%22)  
  (click the badge for details)

## Static Imports

*(FluentJPA makes an extensive usage of static functions, e.g. `SELECT`, `FROM`, etc. Importing them with static import makes the code look more concise and SQL-like)*

**IJ users**: to lookup for the static functions like `SELECT` press *Ctrl+Alt+Space* and then *Alt+Enter* to add it with static import.

**Eclipse users**: edit your *Java > Editor > Content Assist > Favorites* preferences and add the following static imports:

* co.streamx.fluent.SQL.SQL
* co.streamx.fluent.SQL.Operators
* co.streamx.fluent.SQL.ScalarFunctions
* co.streamx.fluent.SQL.AggregateFunctions
* co.streamx.fluent.SQL.Directives
* co.streamx.fluent.SQL.Library

In addition, depending on your database vendor, one of those should be added as well:

* co.streamx.fluent.SQL.MySQL.SQL
* co.streamx.fluent.SQL.Oracle.SQL
* co.streamx.fluent.SQL.PostgreSQL.SQL
* co.streamx.fluent.SQL.TransactSQL.SQL

<!--
  IJ users: edit your *Editor > Code Style > Java > Imports* settings. Ensure 'Static' is checked for your imports.
    > IJ users may add only co.streamx.fluent.SQL.SQL package and check the 'With Subpackages
-->

## [[Vendor Specific SQL]]

By default, FluentJPA generates a "universal" SQL, working with all vendors. Thus calling `registerVendorCapabilities()` is optional, though recommended. Only when using vendor specific capabilities you are **required** to `registerVendorCapabilities()`, since otherwise the extensions might not work correctly.

## [Lombok](https://projectlombok.org)

Follow the link above and proceed with provided install instructions.
Though not strictly required, greatly helps by removing the [boilerplate code](https://en.wikipedia.org/wiki/Boilerplate_code) needed for entity declarations. Throughout this book all the entities will be declared with the help of lombok.

## [[Data Types]]

Mapping between Java and SQL type system is not trivial. Please [[read|Data-Types]] the FluentJPA [[solution|Data-Types]] to the problem.

## Method Coloring

For better readability it's possible to change coloring for SQL mapped methods in IDE (`SELECT`, `FROM`, etc). Try `RGB: 0,64,128` (`#004080`) without *Italic* effect.

**Eclipse users**: Java > Editor > Syntax Coloring. Expand Java and change coloring for <u>*Static Method Invocations*</u> and <u>*Abstract Method Invocations*</u>.

**IJ users**: Editor > Color Scheme > Java. Expand Methods and change Foreground for <u>*Static imported method call*</u> and <u>*Abstract method*</u>.
