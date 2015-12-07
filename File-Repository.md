### Хранение файлов на сервере

Для реализации хранения пользовательских файлов в памяти приложения на данный момент используются два класса, представленные на диаграмме ниже.

![repository_to_wiki2](https://cloud.githubusercontent.com/assets/8055513/11626395/6a10735e-9cf3-11e5-8c6a-f102a2765fe2.png)

_FileRepository_ - singleton-класс, реализующий интерфейс _IFileRepository_. При обращении к нему необходимо проверить, привязана ли уже к экземпляру класса папка для сохранения файлов (используйте для этого функцию _isRootFolderInitialized_). Если привязка ещё не была осуществлена, она производится с помощью функции _createRootFolder_ - сейчас это происходит при первом обращении к контроллеру загрузки файлов.
После того, как адрес для сохранения файлов известен объекту _FileRepository_, сторонний пользователь может использовать функцию _addNewFile_ для загрузки файлов на сервер и функции _GetFileByID_, _GetFiles_ для получения файлов из репозитория для работы с ними. Ниже подробнее описана работа этих функций.

### Загрузка файлов на сервер
Для загрузки файлов на сервер нужно использовать вызов типа:
```java
 FileRepository.repo.addNewFile(part, fileName, "guest");
```
где _part_ - это переменная типа _Part_ из _HttpServletRequest_, _fileName_ - имя файла, извлечённое из реквеста, типа _String_, а _"guest"_ или какая-то другая переменная типа _String_ - имя пользователя.

В этом случае управление передаётся функции _addNewFile_, которая обращается к функции _createCorrectName()_ для создания токена, записывает файл в репозиторий и возвращает объект типа _FileInfo_ со сведениями о нём.

Токен формируется из имени файла и индекса при помощи приватных функций _createCorrectName_ и _isNameCorrect_. Он состоит из имени файла, извлечённого из реквеста при загрузке, и, при необходимости, индекса. Например, три загруженных файла с именем "data" в репозитории будут иметь имена "data", "data_1" и "data_2".

### Получение файлов из репозитория
На данный момент реализовано три типа обращения к репозиторию с целью получения файлов

1. по токену
2. по имени, данному файлу пользователем, и имени пользователя
3. по имени, данному файлу пользователем

Примеры вызовов, соответствующих данным обращениям:
```java
File file = FileRepository.repo.getFileByID(token);
ArrayList<File> allFilesForUser = FileRepository.repo.getFiles(filename, login);
ArrayList<File> allFiles = FileRepository.repo.getFiles(filename);
```

В первом случае, если файл с указанным токеном существует, фунция возвращает единственный объект типа _File_, соответствующий ему. Во втором случае проверяется _ArrayList<FileInfo> files_ в репозитории, и возвращается _ArrayList<File>_ объектов, которые соответствуют указанному имени среди файлов данного пользователя. Третья функция возвращает _ArrayList<File>_ из всех объектов, имевших перед загрузкой данное имя - при введении многопользовательского режима она, скорее всего, будет удалена, используйте с осторожностью.

### Пример использования в контроллере загрузки

```java 
        String savePath = appPath + File.separator + SAVE_DIR;
        if(!FileRepository.repo.isRootFolderInitialized())
        {
            FileRepository.repo.createRootFolder(savePath);
        }
        try {
            String fileName = "";
            for (Part part : request.getParts()) {
                fileName = extractFileName(part);
                FileRepository.repo.addNewFile(part, fileName, "guest");
            }
            response.setCharacterEncoding("UTF-32");
            response.getWriter().write("File " + fileName + " successfully uploaded");
        } catch (Exception ex) {
            response.getWriter().write("There was an error, please try again ");
            response.getWriter().write("Exception info: " + ex.getMessage());
        }
```