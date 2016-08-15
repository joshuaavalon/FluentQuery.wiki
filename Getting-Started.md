##Install
Go to [JCenter](https://bintray.com/joshuaavalon/maven/fluent-query) and find out the latest version. X.X.X should be the version number.
```Gradle
compile 'com.joshuaavalon:fluent-query:X.X.X'
```

##Basic Usage
###Simple SELECT
```java
// SELECT id, name FROM user;
final Cursor result = Query.select("id", "name").from("user").commit(yourSQLiteOpenHelper);