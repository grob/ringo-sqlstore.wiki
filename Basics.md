# Requirements

Ringo SQLstore depends on the package [[ringo-storable|https://github.com/hns/ringo-storable]] being installed:

    ringo-admin install hns/ringo-storable

Depending on the database you want to use you need to place the driver .jar file into the "jars" subdirectory of ringo-sqlstore. **Important:** sqlstore expects driver files named "mysql.jar", "oracle.jar" resp. "postgresql.jar".

# Basics

Setting up Ringo SQLstore basically requires requiring the module and creating a new Store instance, passing the database connection parameters:

    var {Store} = require("ringo-sqlstore");
    var store = new Store({
        "url": "jdbc:h2:mem:test",
        "driver": "org.h2.Driver"
    });

The above example would operate on a H2 in-memory database within the JVM, which is created when the first connection to the database is opened. An example for a PostgreSQL database would look like this:

    var store = new Store({
        "url": "jdbc:postgresql://192.168.1.1/test",
        "driver": "org.postgresql.Driver",
        "username": "test",
        "password": "test"
    });

Depending on the database driver you can add additional properties to the object passed as argument to the Store constructor. Within one application you can instantiate as many stores as needed, each operating on it's own database.

Once the store is set up correctly, you should continue [[defining entities | Mapping]] managed by this store instance.