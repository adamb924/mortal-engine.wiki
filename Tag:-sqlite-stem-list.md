The `<sqlite-stem-list>` reads stems from a [[SQLite|https://www.sqlite.org/index.html]] database instead of an XML file. This is probably the better way to go if you're doing a project with a lot of words.

The element looks just like [[\<stem-list>|Tag: stem list]], so see the explanations there. In this case `<filename>` is a path to a SQLite database.

```xml
        <sqlite-stem-list label="Stem">
            <filename>my-database.sqlite</filename>
            <matching-tag>noun</matching-tag>
        </sqlite-stem-list>
```

## SQLite structure
If you ran the above snippet through Mortal Engine, it would produce `my-database.sqlite` with all of the needed tables. By way of feeble documentation, here is an explanation of the tables and fields.

```sql
create table if not exists Stems ( _id integer primary key autoincrement, liftGuid text  );
```


```sql
create table if not exists Allomorphs ( _id integer primary key autoincrement, stem_id integer);
```


```sql
create table if not exists Forms ( _id integer primary key autoincrement, allomorph_id integer, Form text, WritingSystem text );
```

```sql
create table if not exists Glosses ( _id integer primary key autoincrement, stem_id integer, Form text, WritingSystem text );
```


```sql
create table if not exists Tags ( _id integer primary key autoincrement, Label text );
```

```sql
create table if not exists TagMembers ( tag_id integer, allomorph_id );
```

## Advanced
The `<stem-list>` tag can also contain the [[\<create-allomorphs>|Tag: create-allomorphs]] tag, which will generate stem allomorphs automatically for you. For instance, if you have word-final devoicing, you could put the voiced versions in your stem list, and then automatically generate devoiced allomorphs using [[\<create-allomorphs>|Tag: create-allomorphs]].