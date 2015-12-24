### Хранение файлов на сервере

Для реализации хранения пользовательских файлов в памяти приложения на данный момент используются два класса, представленные на диаграмме ниже.

![repository_to_wiki_3](https://cloud.githubusercontent.com/assets/8055513/11997938/51984f3e-aa9c-11e5-9c38-030be91d9614.png)

_FileRepository_ - класс, реализующий интерфейс _IFileRepository_. Сторонний пользователь может использовать функцию _addNewFile_ для загрузки файлов на сервер и функции _GetFileByID_, _GetFiles_ для получения файлов из репозитория для работы с ними. Ниже подробнее описана работа этих функций.

### Загрузка файлов на сервер
Для загрузки файлов на сервер нужно использовать вызов типа:
```java
 FileRepository.repo.addNewFile(part, fileName, "guest");
```
где _part_ - это переменная типа _Part_ из _HttpServletRequest_, _fileName_ - имя файла, извлечённое из реквеста, типа _String_, а _"guest"_ или какая-то другая переменная типа _String_ - имя пользователя.

В этом случае управление передаётся функции _addNewFile_, которая обращается к функции _createCorrectName_ для создания токена, записывает файл (в виде _ByteArrayInputStream_) в репозиторий и возвращает строку с названием файла, однозначно определяющим его в репозитории (токеном).

Токен формируется из имени файла и индекса при помощи приватных функций _createCorrectName_ и _isNameCorrect_. Он состоит из имени файла, извлечённого из реквеста при загрузке, и, при необходимости, индекса. Например, три загруженных файла с именем "data" в репозитории будут иметь имена "data", "data_1" и "data_2".

### Получение файлов из репозитория
На данный момент реализовано три типа обращения к репозиторию с целью получения файлов

1. по токену
2. по имени, данному файлу пользователем, и имени пользователя
3. по имени, данному файлу пользователем

Примеры вызовов, соответствующих данным обращениям:
```java
ByteArrayInputStream file = FileRepository.repo.getFileByID(token);
ArrayList<ByteArrayInputStream> allFilesForUser = FileRepository.repo.getFiles(filename, login);
ArrayList<ByteArrayInputStream> allFiles = FileRepository.repo.getFiles(filename);
```

В первом случае, если файл с указанным токеном существует, фунция возвращает единственный объект типа _ByteArrayInputStream_, соответствующий ему. Во втором случае проверяется _ArrayList<FileInfo> files_ в репозитории, и возвращается _ArrayList<ByteArrayInputStream>_ объектов, которые соответствуют указанному имени среди файлов данного пользователя. Третья функция возвращает _ArrayList<ByteArrayInputStream>_ из всех объектов, имевших перед загрузкой данное имя - при введении многопользовательского режима она, скорее всего, будет удалена, используйте с осторожностью.

### Пример использования в контроллере загрузки

```java 
try {
   String fileName = ""; 
   String responseToJS = "";
   for (Part part : request.getParts()) {
      fileName = extractFileName(part);
      responseToJS = FileRepository.repo.addNewFile(part, fileName, "guest");
   } 
   response.setCharacterEncoding("UTF-32");
   response.getWriter().write("{\"nameToWrite\": \"" + responseToJS + "\"}");
} catch (IOException ex) {
   throw ex;
}
```