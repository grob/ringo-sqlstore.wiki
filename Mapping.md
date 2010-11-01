# Defining entitites

As with all RingoJS storage implementation entities are defined by calling the store's method `defineEntity()`, passing the name of the entity as first argument. In addition SQLstore requires an object containing the mapping definition as second argument. The purpose of this object is to define the type of each property and in which column the property is stored in. To start right away, in it's simplest form a mapping definition looks like this:

    var Author = store.defineEntity("Author", {
        "properties": {
            "name": "string"
        }
    });

## Table Name Definition

Note that the above definition doesn't specify a table, the ID column or the column the "name" property is stored in, so relying on defaults provided by SQLstore.

If no table name is defined, SQLstore will create a table with the same name and capitalization as the entity defined. The above example would therefor create a table "Author" in your database. You can override this by adding a property "table" to the mapping definition:

    var Author = store.defineEntity("Author", {
        "table": "t_author",
        "properties": {
            "name": "string"
        }
    });

## ID Definition

Our example lacks a definition for the unique ID too, so SQLstore will create a column named "id" in this table. Again this can be overridden:

    var Author = store.defineEntity("Author", {
        "table": "t_author",
        "id": {
            "column": "author_id"
        },
        "properties": {
            "name": "string"
        }
    });

Note that the ID is not part of the "properties" definition. IDs are handled differently than normal properties, and entity instances won't contain an "id" property, instead the ID is stored in a special read only property "_id". For newly created entity instances this property is `undefined` until the instance is persisted.

Entity instances contain a second special property named `_key`, containing the internal instance key. The string representation of this key looks like "Author#null" for transient Author instances, or "Author#123" for persistent ones. Normally you won't need to access the key of an instance.

### ID Sequences

Back to the ID definition. To generate an ID when persisting an instance SQLstore would normally issue a select statement like `SELECT MAX("id") FROM "Author"`, increment it by one and use this as the ID for the newly persisted object. But some databases support ID sequences for generating unique identifiers, which you can add to the ID definition like this:

    var Author = store.defineEntity("Author", {
        "table": "t_author",
        "id": {
            "column": "author_id",
            "sequence": "seq_author_id"
        },
        "properties": {
            "name": "string"
        }
    });

If a sequence has been specified, SQLstore will query it for a unique ID and use the result as identifier for a newly persisted entity instance.

## Properties

Our example entity mapping definition contains the simplest way of defining properties: specify the name of the property and it's type. The following types are supported by SQLstore:

* integer
* long
* short
* float
* double
* character
* string
* byte
* boolean
* date
* time
* timestamp
* binary
* text

Depending on the numeric or string type of a property and the underlying database SQLstore will create a column capable to store the value of a property. For integer and string types you can in addition specify the maximum size of the column. Double and float types additionally accept precision and scale parameters. A special case is the `boolean` type, as some databases don't natively support a boolean datatype. In this case SQLstore uses a single digit column to store the value `0` for false and `1` for true.

To add additional definitions to a property mapping replace the type value in the example above with an object literal. We'll add a maximum length to the name property and specify the name of the column in which it will be stored:

    var Author = store.defineEntity("Author", {
        "table": "t_author",
        "id": {
            "column": "author_id",
            "sequence": "seq_author_id"
        },
        "properties": {
            "name": {
                "column": "author_name",
                "type": "string",
                "length": 200
            }
        }
    });

By default properties accept null values. If you want to prohibit storing null values in a column add a property `nullable` with the value `false` to the property definition:

    "name": {
        "column": "author_name",
        "type": "string",
        "length": 200,
        "nullable": false
    }

As mentioned above, `float` and `double` types additionally accept the properties `precision` and `scale`.

## One-To-One Mappings

Besides properties entity mappings can contain any number of one-to-one mappings (aka "object mappings"). For each of these mappings you need to at least define the mapped entity type. So the minimal version of a one-to-one mapping looks like this:

    var Book = store.defineEntity("Book", {
        "properties": {
            "author": {
                "type": "object",
                "entity": "Author"
            }
        }
    });

Again, when creating the table for the above "Book" entity SQLstore would create a column "author" to store the ID of the author of a Book instance. As with normal properties, this can be overridden:

    var Book = store.defineEntity("Book", {
        "properties": {
            "author": {
                "type": "object",
                "entity": "Author",
                "column": "book_f_author"
            }
        }
    });

For those rare cases where the object mapping uses a different identifier than the ID of the mapped entity, you can also specify the property whose value should be stored in the book's column `book_f_author` by adding the property containing the desired key column in a `foreignProperty` property:

    var Book = store.defineEntity("Book", {
        "properties": {
            "author": {
                "type": "object",
                "entity": "Author",
                "column": "book_f_author",
                "foreignProperty": "author_ssn"
            }
        }
    });

Note that one-to-one mappings are always loaded lazily, so when retrieving a Book instance the author property would contain only an Author instance without any data (besides it's ID). The values of the author would be retrieved using a second SQL query when you access a property of it for the first time.

## One-To-Many Mappings

SQLstore also supports one-to-many mappings (aka "collections"). As with one-to-one mappings you need to at least specify the entity type contained in the collection, and in addition the destination entity's property containing the foreign key:

    var Author = store.defineEntity("Author", {
        "properties": {
            "name": "string",
            "books": {
                "type": "collection",
                "entity": "Book",
                "foreignProperty": "author"
            }
        }
    });

In other words, `foreignProperty` is the name of the property of Book instances containing the ID of an author.

A "collection" walks like an Array, talks like an Array - and isn't an Array. The major difference to normal Javascript arrays is that you can't access an object in a collection using the index position notation `collection[idx]`. Instead you need to call a collection's method `get(idx)` to retrieve an object at a given index position. But collections have a `length` property and you can iterate over it using either `forEach`, `for each` or `for (var idx = 0; idx < collection.length; i += 1)`.

Note that collections are "read only", meaning they don't have any of the Array manipulating methods like push, pop, splice, slice or the like.

Collection mapping definitions accept some other properties with which you can define the order of entities, limit the size of the collection or specify a different local key property:

    "books": {
        "type": "collection",
        "entity": "Book",
        "foreignProperty": "author",
        "localProperty": "author_ssn", // the property containing the local key (defaults to "id")
        "orderBy": "publishDate desc",
        "limit": 1000
    }

## Many-To-Many Mappings

In addition to one-to-many collections SQLstore also supports many-to-many mappings. To use these SQLstore expects a relation entity to be defined in the model:

    store.defineEntity("RelAuthorBook", {
        "table": "t_relation",
        "author": {
            "type": "object",
            "entity": "Author"
            "column": "rel_author"
        },
        "book": {
            "type": "object",
            "entity": "Book",
            "column": "rel_book"
        }
    });

So basically this relation entity consists of two properties "author" and "book", which in our example are one-to-one mappings. Note that SQLstore will add an additional "id" column if you don't specify one since it currently doesn't support combined keys. With this relation entity in place let's define a many-to-many collection for Author instances containing the books belonging to them:

    "books": {
        "type": "collection",
        "entity": "Book",
        "through": "RelAuthorBook", // the entity to join with
        "join": "RelAuthorBook.book == Book.id", // the join predicate
        "foreignProperty": "RelAuthorBook.author" // the column containing the foreign key
    }

Note that the `foreignProperty` contains a "qualified" property name as value, meaning it is prefixed with the entity it belongs to. This is necessary for SQLstore to identify the column containing the foreign key, without the entity type prefix the Author entity would be assumed, leading to a broken SQL statement.

As with one-to-many collections you can additionally specify `limit`, `orderBy` and a `localProperty` different than the default "id".

### Additional Join Predicates

Let's assume our Book instances should get a collection containing "editor" authors. To define this collection our above "RelAuthorBook" entity above needs another property containing a boolean flag indicating that the author of a book belongs to the editors of it:

    store.defineEntity("RelAuthorBook", {
        "table": "t_relation",
        "author": {
            "type": "object",
            "entity": "Author"
            "column": "rel_author"
        },
        "book": {
            "type": "object",
            "entity": "Book",
            "column": "rel_book"
        },
        "isEditor": "boolean"
    });

Now let's define the collection in the Book entity mapping:

    "editors": {
        "type": "collection",
        "entity": "Author",
        "through": "RelAuthorBook",
        "join": "RelAuthorBook.author == Author.id && RelAuthorBook.isEditor == true",
        "foreignProperty": "RelAuthorBook.book"
    }

With this SQLstore would issue the following SQL statement to populate the collection:

    SELECT "Author"."author_id" FROM "Author" INNER JOIN "Relation"
        ON "Relation"."rel_author" = "Author"."author_id" AND "Relation"."isEditor" = true
        WHERE "Relation"."rel_book" = 1


## Aggressive Collection Loading

By default collections are loaded lazily, which means SQLstore will retrieve the list of entity IDs when first accessing a collection property or method, and load the entities themselves one by one when a property of them is accessed. Depending on the collection size this can lead to a massive amount of SQL statements (imagine iterating over a huge collection), therefor you can define eager or *aggressive* loading of collections by setting the property `loadAggressive` within the collection definition to true. Note that this works for both one-to-many and many-to-many collections.

    "books": {
        "type": "collection",
        "entity": "Book",
        "foreignProperty": "author".
        "loadAggressive": true
    }

## Partitioned Collections

SQLstore supports another collection optimization: partitioned collections. When a partitioned collection is first accessed, SQLstore retrieves the list of entity IDs depending on the collection filtering and creates partitions with a default size of 100 (this can be overridden). When accessing an object within this collection, SQLstore aggressively loads the partition in which the object resides using a single SQL statement and creates the entities in this partition. Partitioned collections can improve performance for big collections, however keep in mind that most databases have a maximum allowed size of `where value in (values)` clauses, so a single partition should not be bigger than that.

    "books": {
        "type": "collection",
        "entity": "Book",
        "foreignProperty": "author".
        "isPartitioned": true,
        "partitionSize": 200
    }

