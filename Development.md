The main functionality of Querydsl is to map a query model into an underlying query, execute it, and return the results. This page summarizes how and where the query transformation is defined for various modules.

The query types are top level queries and subqueries and expressions are divided into the following types
* Constant - for constants such as Strings, numbers and entity instances
* FactoryExpression - for row based result processing
* Operation - for common supported operations and function calls
* ParamExpression - for bindable query parameters
* Path - for variables, properties and collection member access
* SubQueryExpression - for subqueries
* TemplateExpression - for custom syntax

The String based serializations (JPA, JDO and SQL) share common superclasses for the serialization logic
* Operation templates https://github.com/mysema/querydsl/blob/master/querydsl-core/src/main/java/com/mysema/query/types/Templates.java
* Serialization https://github.com/mysema/querydsl/blob/master/querydsl-core/src/main/java/com/mysema/query/support/SerializerBase.java 

### collections

String based serialization

* Operation templates https://github.com/mysema/querydsl/blob/master/querydsl-collections/src/main/java/com/mysema/query/collections/CollQueryTemplates.java
* Serialization https://github.com/mysema/querydsl/blob/master/querydsl-collections/src/main/java/com/mysema/query/collections/CollQuerySerializer.java

### hibernate-search

Lucene query serialization

* Serialization https://github.com/mysema/querydsl/blob/master/querydsl-hibernate-search/src/main/java/com/mysema/query/hibernate/search/SearchSerializer.java

### jdo

String based serialization into JDOQL

* Operation templates https://github.com/mysema/querydsl/blob/master/querydsl-jdo/src/main/java/com/mysema/query/jdo/JDOQLTemplates.java
* Serialization https://github.com/mysema/querydsl/blob/master/querydsl-jdo/src/main/java/com/mysema/query/jdo/JDOQLSerializer.java

### jpa

String based serialization into JPQL

* Operation templates https://github.com/mysema/querydsl/blob/master/querydsl-jpa/src/main/java/com/mysema/query/jpa/JPQLTemplates.java
* Serialization https://github.com/mysema/querydsl/blob/master/querydsl-jpa/src/main/java/com/mysema/query/jpa/JPQLSerializer.java

### lucene3

Serialization into Lucene 3 query

* Serialization https://github.com/mysema/querydsl/blob/master/querydsl-lucene3/src/main/java/com/mysema/query/lucene/LuceneSerializer.java

### lucene4

Serialization into Lucene 4 query

* Serialization https://github.com/mysema/querydsl/blob/master/querydsl-lucene4/src/main/java/com/mysema/query/lucene/LuceneSerializer.java

### mongodb

Serialization into Mongodb query

* Serialization https://github.com/mysema/querydsl/blob/master/querydsl-mongodb/src/main/java/com/mysema/query/mongodb/MongodbSerializer.java

### sql

String based serialization into SQL

* Operation templates https://github.com/mysema/querydsl/blob/master/querydsl-sql/src/main/java/com/mysema/query/sql/SQLTemplates.java
* Serialization https://github.com/mysema/querydsl/blob/master/querydsl-sql/src/main/java/com/mysema/query/sql/SQLSerializer.java

SQL dialect specific customizations are in subclasses of SQLTemplates