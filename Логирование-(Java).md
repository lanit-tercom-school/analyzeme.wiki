# Logging for Java app

## Оглавление

 * [Инструменты логирования](#tech)
 * [Guideline](#guide)
    - [Как подключить логгер](#howto)
    - [Уровни логирования](#levels)
    - [Стиль записей](#style)


## <a name="tech"></a> Инструменты логирования в нашем приложении

[Logback](http://logback.qos.ch/)

t.b.c.

[SLF4J](http://www.slf4j.org/)

t.b.c.

[Syslog4j](http://syslog4j.org/)

t.b.c.

## <a name="guide"></a> Guideline

### <a name="howto"></a> Общее
Для использования логгера добавьте:
```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
```

За исключением особых случаев, создавайте один логгер на класс, например:
```java
private static final Logger LOGGER;
static {
    LOGGER = LoggerFactory.getLogger(
             "com.analyzeme.controllers.IndexController");
}
```

### <a name="levels"></a> Уровни логирования

Logback предоставляет шесть стандартных уровней логирования. Их трактовка зависит от конкретного приложения, в нашем случае принята следующая:

```java
//Очень подробное описание происходящего (вплоть до записи каждой итерации цикла) 
//по умолчанию не отображается в общем логе
LOGGER.trace("message");

//Вход/выход нетривиального метода, важное событие/ветвление внутри метода
LOGGER.debug("message");

//Ошибки, связанные с неверным вводом или др. (обрабатываемые)
//сведения о жизненном цикле всей системы и обращении к внешним источникам
LOGGER.info("message");

//Для непредвиденных ошибок, которые не допускают завершения работы конкретного сценария
LOGGER.warn("message");

//Для ошибок, после которых приложение не сможет продолжать работу
LOGGER.error("message");
```

Отображение логов настраивается в файле logback.xml, соотношение отображаемые уровни/режим приведено в таблице ниже

displayed\level on |TRACE |	DEBUG |	INFO |	WARN |	ERROR |	OFF
|-----|-----|-----|----|-----|----|-----|
TRACE |	YES |	NO |	NO |	NO |	NO |	NO
DEBUG |	YES	| YES	| NO	| NO |	NO	| NO
INFO|	YES	|YES|	YES	|NO	|NO	|NO
WARN|	YES|	YES|	YES|	YES	|NO	|NO
ERROR|	YES|	YES|	YES|	YES	|YES|	NO

В нашем случае режим отображения - DEBUG, т.е. в списке вы увидите всё, кроме TRACE-уровня.

### <a name="style"></a> Культура ведения логов

1. Используйте только английский язык
2. Для каждого класса используйте один логгер с названием вида `com.analyzeme.{package}.{className}`. В исключительных ситуациях допустимо использование дополнительного логгера вида `com.analyzeme.{package}.{className}.{methodName}`
3. Используйте верные [уровни](#levels) ведения логов

 ```java
 //так не надо
 LOGGER.error("getName(): method started");
 //так тоже
 LOGGER.trace("veryImportantDatabase(): connection failed");
 ```
4. Общая схема записи `{имяМетода}(): {название объекта/операции} {суть сообщения}`. Например:

 ```java
 LOGGER.debug("analyze(): analysis started");
 ```
5. Пишите краткие сообщения

 ```java
 //плохая мысль
 "doPut(): workflow was not able to start properly because of resource not being able to lock. Resource name: {0}."
 //лучше
 "doPut(): workflow cannot be started: resource '{0}' was not acquired."
 ```
6. Используйте одни и те же названия/формулировки для одного и того же объекта/события

 ```java
 //не так
 LOGGER.info("Prediction model {0} was loaded", pm.ID);
 LOGGER.info("PredictionModel (ID={0}) decrypted successfully", pm.ID);
 LOGGER.info("Cannot link PM: {0} to product (ID={1})", pm.ID, product.ID);
 ```

7. Для логирования сведений об объекте реализуйте его метод `toString()`. Для крупных объектов есть смысл предусмотреть метод `toShortString()` с важными сведениями.

 ```java
 //не надо
 LOGGER.debug(obj.getName());
 LOGGER.debug(obj.getID());
 LOGGER.debug(obj.get100500otherProperties());
 ````
8.  Для исключений также используйте метод `toString()`. Нежелательно использовать просто `getMessage()`, т.к. вы потеряете достаточное количество информации.
9.  Не программируйте в логах

 ```java
 //нет!
 LOGGER.info("Processing replicate {0}." + (++replicateIndex));
 ```