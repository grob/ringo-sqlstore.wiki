# Queries

Like with all RingoJS storage implementations queries in Ringo SQLstore are programmatically constructed, starting with two static entity constructor methods:

## .all()

Retrieves all persisted instances of an entity.

    store.defineEntity("Author", {
        "properties": {
            "name": "string"
        }
    });
    // ... create and persist instances
    var authors = Author.all();

`.all()` is a convenient equivalent of `Author.query().select()` (see below).

## .query()

`.query()` creates a new Query instance and returns it. Query instances offer a set of methods to programmatically create complex queries for retrieval.

    store.defineEntity("Author", {
        "properties": {
            "firstName": "string",
            "lastName": "string"
        }
    });
    // ... create and persist instances

    // retrieve all authors whose ID is greater than 10
    var authors = Author.query().greater("id", 10).select();

All query methods return the query instance they are called upon, so complex queries can be defined by simply chaining criteria methods. Note that currently all methods are chained using boolean AND. See `.filter()` below on how to create complex queries using OR or any combination of boolean operators.

## Query Methods

### .select()

`.select()` is the last method in a query chain. It issues the query against the database and returns an Array containing the results, which are by default lazy-loaded entity instances.

    store.defineEntity("Author", {
        "properties": {
            "firstName": "string",
            "lastName": "string"
        }
    });
    // ... create and persist instances

    // retrieve all authors
    var authors = Author.query().select();

In addition `.select()` optionally accepts a single string argument, which can be either the name of an entity property or `*`.

    // return all author names
    var names = Author.query().select("lastName");

A star as argument tells SQLstore to eagerly load all matched entity instances, so the Array returned contains fully loaded instances. Note that this doesn't affect object- or collection mappings defined for an entity, these are populated when first accessed.

    // eagerly load all author instances
    var authors = Author.query().select("*");

### .equals(), .greater(), .greaterEquals(), .less(), .lessEquals()

These methods are equivalent to the Javascript comparison operators `==`, `>`, `>=`, `<` and `<=`. All methods expect two arguments, the first being the property name and the second the value.

    // authors with the same last name "Doe"
    var authors = Author.query.equals("lastName", "Doe").select();
    // authors whose ID is greater than 10
    var authors = Author.query.greator("id", 10).select();
    // authors whose ID is greater than or equal 10
    var authors = Author.query.greatorEquals("id", 10).select();
    // authors whose ID is less than 10
    var authors = Author.query.less("id", 10).select();
    // authors whose ID is less than or equal 10
    var authors = Author.query.lessEquals("id", 10).select();

### .orderBy

Any result returned by `.select()` can be ordered by a property value, ascending or descending.

    // sort by lastName ascending and firstName descending
    var authors = Author.query().orderBy("lastName").orderBy("firstName", "descending");

The default order is ascending, both order directions can be abbreviated using "asc" or "desc".

### .limit()

`.limit()` restricts the result of a query to a defined length.

    // the first 10 authors
    var firstTen = Author.query().orderBy("id").limit(10).select();

### .offset()

Using `.offset()` you can define the index position of the first result item of a query:

    // starting with the 10th author
    var authors = Author.query().orderBy("id").offset(10).select();

### .range()

`.range(from, to)` is a convenient method to use eg. for paged display of an entity collection:

    // authors 10 to 19
    var authors = Author.query().range(10, 20).select();

Note that the `from` argument is zero-based, and the `to` argument is exclusive.

### .filter()

`.filter(condition)` is a powerful method to easily create complex queries. It's probably easiest to think of a filter  as the inner portion of an `if` statement:

    // all authors with last name "Doe"
    var authors = Author.query().filter("lastName == 'Doe'").select();
    // additional age constraint
    var authors = Author.query().filter("lastName == 'Doe' && age > 42").select();
    // even more complex
    var authors = Author.query().filter("(lastName == 'Foo' || lastName == 'Doe') && age > 42").select();
    // boolean values are supported too
    var authors = Author.query().filter("famous == true").select();

As in all other Query methods SQLstore will translate the property names into column names, ensuring correct string quotation and translating Javascript operators into their SQL equivalent. Depending on the underlying database boolean values as in the last example above are translated into 0 or 1 (if the database doesn't natively support boolean values).

Note that the logical operator `!` is not supported, as `.filter()` doesn't do any type coercion.

### .join()

`.join(entity, predicate)` allows to define an SQL inner join using a relation entity.

    var Author = store.defineEntity("Author", {
        "properties": {
            "name": "type": "string"
        }
    };
    var Book = store.defineEntity("Book", {
        "properties": {
            "title": "string"
        }
    };
    var Relation = store.defineEntity("Relation", {
        "properties": {
            "author": {
                "type": "object",
                "entity": "Author"
            },
            "book": {
                "type": "object",
                "entity": "Book"
            }
        }
    };

    // authors of all books
    var authors = Author.jquery().join(Relation, "Relation.author == Author.id").select();
    // all authors of the book with ID 1
    var authors = Author.query().join(Relation, "Relation.author == Author.id").equals("Relation.book", 1).select();

Note that within a join predicate you must use prefix the property names with the entity types (separated with a dot) to tell SQLstore which property to use (the default behavior is to use the entity the query is created for, which in many cases would product an invalid statement). So a join query basically consists of the following parts:

* create a query for the entity instances you want to retrieve (in the above examples `Author.query()`)
* specify the join by passing the relation entity as first argument and the join predicate as second.
* append additional criteria as needed
* `.select()` issues the query against the database

The resulting SQL statement of the last example above looks like this:

    SELECT "Author"."id" FROM "Author" INNER JOIN "Relation" ON "Relation"."author" = "Author"."id" WHERE "Relation"."book" = 1
