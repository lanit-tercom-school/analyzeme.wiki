# Навигация

## JSP 

#### AnalyzeMe
Стартовая страница сайта - AnalyzeMe, Home, index - доступна по адресам `./` или `./index`.

Для её редактирования нужно изменять файл `analyzeme\src\main\webapp\WEB-INF\views\index.jsp`

#### Preview

Страница превью данных доступна по ссылке `./data`. Так как сейчас нет каталога и соответствующей страницы, переход осуществляется прямо на `./data/spb`

Для её редактирования нужно изменять файл `analyzeme\src\main\webapp\WEB-INF\views\preview.jsp`

#### R Configuration

Изменение настроек R обработчиков происходит по ссылке `./config`.

Страница - `analyzeme\src\main\webapp\WEB-INF\views\config.jsp`

## Angular

Редактирование ангулярной части приложения осуществляется в папке `analyzeme\src\main\webapp\resources\theme\angular2app\app`, подробнее см. соответствующие страницы Wiki.

#### Demo

По кнопке Try Now открывается демо-проект с двумя загруженными файлами. Ссылка - `./app/demo`

#### ProjectList

Из Try Now можно попасть в список проектов по ссылке `./app/projectsList`.

#### Project

Рабочая страница конкретного проекта доступна из ProjectList по ссылке `./app/{project_id}/`