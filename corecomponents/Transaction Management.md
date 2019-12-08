## Overview

A database transaction is a logical unit of work that is executed against a database
for data insertion, retrieval or updates. It consists of one or more database operations
that must be successfully completed before changes can be committed to the database.
If any of the database operations fails, there should be no persistent effect, on the database, whatsoever.
Thus, database transactions are utilized for consistency and to effectively maintain the integrity of data stored in the database.

Unify framework makes available mechanisms for managing transactions including support for transaction propagation control, nested transactions, cross-database transactions and savepoints. These mechanisms, provided by the _DatabaseTransactionManager_ component, are integrated with the platform's persistence framework and business service framework.

<img src="images/txnmanagementcomponents.png" alt="Transaction Management Components" width="357" align="center">

Figure 1.0 Transaction management components

You apply transaction management to your applications by:
* Manipulating the _DatabaseTransactionManager_ and _Database_ components programmatically
* Utilizing the integration with _BusinessService_ components using dedicated Java annotations and supporting methods

## Programmatic Transaction Management

### Programmatic Single level Transaction Management

### Programmatic Nested Transaction Management

### Programmatic Savepoint

## Annotation-based Transaction Management

### Annotation Single level Transaction Management

### Annotation Nested Transaction Management

