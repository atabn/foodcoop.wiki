## Testing ‘foodcoop’


Due to time constraints it has been not possible to use JUnit to run unit tests, since for JUnit a special version of Glassfish needs to be setup and configured (embedded Glassfish) to make in-container tests. We plan to do it for v2.

Nevertheless, some primitive test routines are included in some of the JSF backing beans. During development this routines are activated manually. These routines generally test JPA accesses, and they mostly test scenarios involving cascading deletes from the database. (which has caused much headache during development).

As an example see the package ‘ataban.foodcoop.test’:
There we have a class that tests database accesses for various entity type like ‘Product’, ‘Category’, ‘Producer’, ‘ProductSelling’.  We test here also if cascading delete works – when we delete a ‘Product’ from the DB, we expect its associated ‘ProductSelling’ record to be deleted as well.

It was planned to (learn and) run Selenium tests, but again due to time constraints this has not been possible. It is planned for v2.
