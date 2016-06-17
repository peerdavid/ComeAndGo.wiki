# Setup a database in playframework

I am going to explain how to integrate a MySQL-database in playframework.

## Setup database
First run
```cmd
sudo apt-get install mysql-server
```
then install MySQL-Workbench
```cmd
sudo apt-get install mysql-workbench
```
After you have finished that, start MySQL, create a connection, set hostname and user to connect with and create a database using
```sql
CREATE DATABASE PlayExample
```

## Connect playframework to your database
This part shows you, how to add the dependencies to your play project, which does the communication for you.
First add this line to your `build.sbt`
```sbt
libraryDependencies += "mysql" % "mysql-connector-java" % "5.1.18"
```
Then do all the configurations in `application.conf`
```conf
db.default.driver=com.mysql.jdbc.Driver
db.default.url="jdbc:mysql://localhost/PlayExample?characterEncoding=UTF-8"
db.default.user=root
db.default.password="root"
```
These lines tell play to connect via jdbc driver to the database specified in `url`.

After restarting your PC the database is connected successfully.

## Setup EBEAN
Ebean is our ORM-mapper which maps your entities coded in `Java` to the database specified format.
For example it wraps your primitive types `int` to `INTEGER` and `String` into `VARCHAR(30)`.
This is a big advantage, because you can programm your entity types as Java classes and you do not have to type raw SQL statements.

First add `PlayEbean` to your `build.sbt`:
```sbt
lazy val `test` = (project in file(".")).enablePlugins(PlayJava, PlayEbean)
```
Then include the ebean plugin into your `plugins.sbt`:
```sbt
addSbtPlugin("com.typesafe.sbt" % "sbt-play-ebean" % "2.0.0")
```
After that you have to tell Ebean, where to find its model classes.
Add this line to `application.conf`, where `models` is the name of your package including all your model classes:
```conf
ebean.default=["models.*"]
```
After restart, your project has Ebean ORM mapping included.
Now we can think of creating entity classes.

## Create an entity class
You can think of one class, including all attributes and data types which will be later stored to the database.
All entity classes have to inherit from `Model` in package `com.avaje.ebean.Model`. Here is an example:
```java
import com.avaje.ebean.Model;

import javax.persistence.Entity;
import javax.persistence.Id;

@Entity
public class MetaData extends Model {
   @Id
   private int userId;

   private String meta;

   // getters and setters
}
```
Note, that you can specify primary keys, and all other important things like constraints via `annotations`. Here you see `@Id` which defines the primary key. Other annotations can be found on http://ebean-orm.github.io/.

### Storing data into database
```java
MetaData md = new MetaData();
md.setId(55);
md.set("Example");
md.save();  // store into database
```
### Reading data from database
Use the class `Ebean` which allows you to set `WHERE`, `ORDERBY` and other necessary statements in SQL. In this example we will get a list of all elements with `userId = 5`:
```java
List<MetaData> result = Ebean.find(MetaData.class)
                                 .where().eq("userId", 5)
                                 .findList();
```

### Update data in database
First you have to get the object you want to update with the above code.
Then you can just edit values using setter methods:

```java
// md is object of type MetaData
md.setId(100);
md.update();
```

### Joins and other complex queries
Because it's hard to merge attributes inside java classes, it's also hard to handle join results. Ebean does not support complex join statements. You can use `LEFT OUTER JOIN` for example to filter all entities which have a `NULL` in one table using
```java
Ebean.find(MetaData.class).join("LEFT OUTER JOIN...")
```
but in general it's better to implement and simulate joins using the `.where()` statement.

### Transactions
Imagine a bankaccount where you have to guarantee, paying something with your account does successfully credit the receivers balance and successfully decreases from your account. We want to reach either both actions are done successfully or none of them are even done. We can do this by calling a transaction:
```java
Ebean.beginTransaction();
try {
// do your actions here

Ebean.commitTransaction();
} catch (Exception e) {
// do some error handling here or leave blank
} finally {
Ebean.endTransaction();
}
```
or in a little simpler way with annotation "Transactional" before method:
```java
import play.db.ebean.Transactional;

@Transactional
public Result done(long id) {
    Task task = Task.find.byId(34L);
doSomething();
    task.save();
    return ok();
}
```
### Additional annotations
You can use `@NotNull`, `@Formats.DateTime(pattern="dd/MM/yyyy")` to force a special date format, `@Constraints.Min(10)` to set a minimum value 10 to some attribute, `@Index` for creating an index on that attibute.

To create relationships between tables and to use commands like `ON DELETE CASCADE` like in SQL, also use annotations:
```java
@Entity
public class Owner
{
    @OneToOne(cascade=CascadeType.ALL)
    private DrivingLicense license;

    @OneToMany(mappedBy="owner", cascade={CascadeType.PERSIST, CascadeType.MERGE})
    private Collection cars;
    ...
}

@Entity
public class DrivingLicense
{
    private String serialNumber;
    
    ...
}

@Entity
public class Car
{
    private String registrationNumber;

    @ManyToOne(cascade={CascadeType.PERSIST, CascadeType.MERGE})
    private Owner owner;
    
    ...
}
```
Here we have ...

## Evolutions
### General about evolutions
We need to get control of how our ORM-mapper does changes to the database. Examples here are adding attributes or constraints.
Playframework does this by adding multiple files in `conf/evolutions/default` which are numbered by `1.sql`, `2.sql` ... `n.sql` where SQL statements are located. By default, `1.sql` is generated automatically.
```sql
# --- Created by Ebean DDL
# To stop Ebean DDL generation, remove this comment and start using Evolutions

# --- !Ups
create table meta_data (
user_id integer auto_increment not null,
meta varchar(255),
constraint pk_meta_data primary key (user_id)
);

# --- !Downs

drop table if exists meta_data;
```
If you edit your entity class, Play does first execute the `# --- !Downs` section which would mean, it would also drop the content of the tables and that would be bad. The second thing to be done is the `# --- !Ups` section. 
We will need to disable these automatical DDL creation, to avoid deleting all the table's data. We can do this by removing the above comment.

`Note: `What happens if we delete an entity class inside our play project? The occuring problem is, that all lines manipulating this entity inside `1.sql` will also be removed, more precisely this would mean that the line for dropping this table in database would also be removed.
Play handles this by adding a separate table called `play_evolutions` into database, where all Ups and Downs from the before execution are stored and executed. In this example, Play would run the query to drop the table although this is not specified in 1.sql.

### Specifying demo data on startup
Due to the fact that Play checks all files in `conf/evolutions/default` after changing a schema, it is possible to use one of these to set data on configuration. We will need this to insert an account for admin automatically when we configure a new Come&Go System. These settings will be done in `2.sql`.

### How to enable evolution in Play
Add this to your `build.sbt`:
```sbt
libraryDependencies += evolutions
```
If this dependency is added, Play will use the files located in `conf/evolution/{dbName}` to apply on the database tables.

`IMPORTANT NOTE:` If you specify a query in one of the evolution files, and it needs to contain a semicolon escape it by using `;;` instead of `;`. Otherwise Play would mean the query ends at the single semicolon.

Created by Haberl Stefan @habs_repository on 14th of March 16