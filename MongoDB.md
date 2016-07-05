# MongoDB
* Лицезия - бесплатная  
* Возможна установка в heroku через [аддон](https://elements.heroku.com/addons/mongolab). В бесплатной версии для хранения данных доступно 496 MB
* NoSQL БД. Работы с данными происходит через JSON
* Данные доступны с клиента через [REST API](https://docs.mongodb.com/ecosystem/tools/http-interfaces/#simple-rest-api)

## Работа с данными на сервере
### Через официальный [драйвер](https://mongodb.github.io/mongo-java-driver/)
```java
//Подключение
MongoClient mongoClient = new MongoClient( "localhost" );
DB db = mongoClient.getDB( "mydb" );
//Добавление данных
DBCollection coll = db.getCollection("testCollection");
BasicDBObject doc = new BasicDBObject("name", "MongoDB")
        .append("type", "database")
        .append("count", 1)
        .append("info", new BasicDBObject("x", 203).append("y", 102));
coll.insert(doc);
```
 [Ссылка](http://mongodb.github.io/mongo-java-driver/2.13/getting-started/quick-tour/) на краткий туториал
### Через ORM
Список библиотек  
* [MongoJack](https://github.com/mongojack/mongojack) позволяет использовать анотации библиотеки jackson для связки с монгой
* [Spring MongoDB](http://projects.spring.io/spring-data-mongodb/) - стандартная библиотека спринга 

[Еще библиотеки](https://docs.mongodb.com/ecosystem/drivers/java/#third-party-frameworks-and-libraries)
