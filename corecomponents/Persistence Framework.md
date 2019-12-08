## Overview

The persistence framework provides components for storing and maintaining data in a relational database. Data is organized in table structures that have relationships with one another. Each table has a set of columns and represents a business entity with a corresponding set of attributes. An instance of a particular entity is stored as a row – a data record in the equivalent table. Persistence operations also allows rows to be created, retrieved, updated and deleted.

The framework allows you to map a Java class and its fields, as an entity definition, to a database table and its columns respectively.

Actual database servers are connected to by datasource components using appropriate database dialect components. 

<img src="images/databasecomponents.png" alt="Database Components" width="587" align="center">

Figure 1.0 Database components

## Entity Definition

An entity class can be mapped to a database table, view or a table-view combination. You define an entity class by annotating a Java bean class that implements the _Entity_ interface with the _@Table_ or _@View_ annotation
and using other supporting annotations like _@Id_, _@Column_  and _@ListOnly_ to specify persistent properties.

### Table Mapping

_Author_ entity class maps to 'AUTHOR' table.

Listing 1: Author.java

```java
@Table
public class Author extends AbstractEntity {

    @Id
    private Long id;

    @Column
    private String name;

    @Column
    private String telephone;

    @Column
    private String email;
    
...
}
```

Listing 2: AUTHOR table

```sql
CREATE TABLE AUTHOR(
    AUTHOR_ID BIGINT PRIMARY KEY NOT NULL,
    NAME VARCHAR(24) NOT NULL,
    TELEPHONE VARCHAR(24) NOT NULL,
    EMAIL VARCHAR(24) NOT NULL
)
```

### Table-view Mapping

_Book_ entity class maps to 'BOOK' table and 'V_BOOK' view.

Listing 3: Book.java

```java
@Table
public class Book extends AbstractEntity {

    @ForeignKey(Author.class)
    private Long authorId;

    @Id
    private Long id;

    @Column
    private String title;

    @Column
    private String genre;

    @Column
    private Double price;

    @ListOnly(key = "authorId", property = "name")
    private String authorName;
...
}
```

Listing 4: BOOK table

```sql
CREATE TABLE BOOK(
    BOOK_ID BIGINT PRIMARY KEY NOT NULL,
    AUTHOR_ID BIGINT NOT NULL,
    TITLE VARCHAR(24) NOT NULL,
    GENRE VARCHAR(16) NOT NULL,
    PRICE FLOAT NOT NULL,
)
```

Listing 5: V_BOOK view

```sql
CREATE VIEW V_BOOK(
    BOOK_ID, AUTHOR_ID, TITLE, GENRE, PRICE, AUTHOR_NAME
) AS SELECT T1.BOOK_ID, T1.AUTHOR_ID, T1.TITLE, T1.GENRE, T1.PRICE, T2.NAME
FROM BOOK T1 LEFT JOIN AUTHOR T2 ON T2.AUTHOR_ID = T1.AUTHOR_ID;
```

### Managed View Mapping

_BookView_ entity class maps to 'V_BOOK' view.

Listing 6: BookView.java

```java
@View(
    name = "V_BOOK", primaryAlias = "t1",
    tables = {
        @TableRef(alias = "t1", entity = Book.class),
        @TableRef(alias = "t2", entity = Author.class) },
    restrictions = {
        @ViewRestriction(type = RestrictionType.EQUALS,
        leftProperty = "t1.authorId", rightProperty = "t2.id")})
public class BookView extends AbstractEntity {

    @Id
    private Long bookId;

    @ListOnly(property = "t1.title")
    private String bookTitle;

    @ListOnly(property = "t1.genre")
    private String bookGenre;

    @ListOnly(property = "t1.price")
    private Double bookPrice;

    @ListOnly(property = "t2.id")
    private Long authorId;

    @ListOnly(property = "t2.name")
    private String authorName;
...
}
```

Listing 7: Managed V_BOOK view

```sql
CREATE VIEW V_BOOK(
    BOOK_ID, AUTHOR_ID, BOOK_TITLE, BOOK_GENRE, BOOK_PRICE, AUTHOR_NAME
) AS SELECT T1.BOOK_ID, T1.AUTHOR_ID, T1.TITLE, T1.GENRE, T1.PRICE, T2.NAME
FROM BOOK T1 LEFT JOIN AUTHOR T2 ON T2.AUTHOR_ID = T1.AUTHOR_ID;
```

## Database Operations