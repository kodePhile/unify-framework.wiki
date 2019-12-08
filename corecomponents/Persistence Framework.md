## Overview

The persistence framework provides components for storing and maintaining data in a relational database. Data is organized in table structures that have relationships with one another. Each table has a set of columns and represents an entity with a corresponding set of attributes. An instance of a particular entity is stored as a row – a data record in the equivalent table. The framework allows you to map a Java class and its fields, as an entity definition, to a database table and its columns respectively. Persistence operations also allows rows to be created, retrieved, updated and deleted.

Actual database servers are connected to by datasource components using appropriate database dialect components. 

<img src="images/databasecomponents.png" alt="Database Components" width="587" align="center">

Figure 1.0 Database components


