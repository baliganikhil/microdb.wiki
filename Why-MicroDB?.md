### Reduce Application Code
Application developers spend a lot of time writing similar code for different applications. For example, many applications capture and store email addresses. However, application developers write code to verify the correctness of the email address (perhaps using regular expressions). The email address is stored in the database as a string only if the email address was found to be valid. Databases don't recognise email addresses - they simply store them as strings. MicroDB aims to solve this problem by bringing standard validations to the DB level.

### Understand Types
Similar to the example given above, databases ordinarily simply store values as strings and numbers. They don't understand the value that is being stored. For example, both age and price are stored as numbers. MicroDB supports several custom types and understands the data that is being stored. For example, when price is stored, currency code is stored along with it, making your data richer and allows for currency conversion in the future.

### Table Types
MicroDB supports multiple table types depending on the use case at hand. The following table types are supported by MicroDB

* Standard
* Header-Detail
* Hierarchical
* Lookup
