#Состав Angular 2 приложения<a name="top"></a>#

Мы пишем приложения, составляя **_HTML-шаблоны_**, пишем классы **_компонентов_** для управления этими шаблонами, помещаем логику приложения в **_сервисы_**, и передаем верхний корневой **_компонент_** Angular-загрузчику.

![Архитектура Angular 2 приложения](https://angular.io/resources/images/devguide/architecture/overview2.png)

Архитектурная диаграмма выделяет 8 основных составляющих Angular 2 приложения:

1. [Модуль](#Модуль)
2. [Компонент](#Компонент)
3. [Шаблон](#Шаблон)
4. [Мета-данные](#Мета-данные)
5. [Привязка данных](#Привязка-данных)
6. [Сервис](#Сервис)
7. [Директива](#Директива)
8. [Инъекция зависимостей](#Инъекция-зависимостей)

##Модуль

![Модуль](https://angular.io/resources/images/devguide/architecture/module.png) 

По задумке, Angular 2 приложения - модульные. 

В основном, мы собираем наше приложение из нескольких модулей.

Обычный модуль - связный блок кода, реализующего одну функциональность. Модуль экспортирует какую-либо цельную сущность (например, сервис или компонент).

>app.component.js
```javascript
//Пример реализации модуля 'app' на JavaScript
(function(app) {
    //Экспортируемая сущность
    app.SomeService = 
        ng.core.Class({
            constructor : function() {}
        });
})(window.app || (window.app = {}));
```

[вверх](#top)
***
##Компонент##

![Компонент](https://angular.io/resources/images/devguide/architecture/hero-component.png)

Мы прописываем логику приложения, поддерживающую _вид_(**_view_**) компонента, внутри класса.
_Класс_ взаимодействует с _видом_ через API свойств и методов. 

`HeroListComponent`, например, может иметь свойство `heroes`, возвращающее массив героев, полученный от сервиса. Компонент может иметь метод `onSelect()`, который устанавливает свойство `selectedHero`, когда пользователь щелкает по герою из этого списка. [Демонстрация на plnkr.co](http://embed.plnkr.co/7FukTB/)

>hero-list.component.js
```javascript
(function(app) {
  /* global ng */
  function Hero(id, name) {
    this.id = id;
    this.name = name;
  }
  app.HeroListComponent =
    ng.core.Class({
      constructor: function() {
        this.selectedHero = null;
        this.heroes = [
                { "id": 11, "name": "Mr. Nice" },
                { "id": 12, "name": "Narco" },
                { "id": 13, "name": "Bombasto" },
                { "id": 14, "name": "Celeritas" },
                { "id": 15, "name": "Magneta" },
                { "id": 16, "name": "RubberMan" },
                { "id": 17, "name": "Dynama" },
                { "id": 18, "name": "Dr IQ" },
                { "id": 19, "name": "Magma" },
                { "id": 20, "name": "Tornado" }
              ];
      },
      onSelect : function(hero) {
          this.selectedHero = hero;
      }
    });
})(window.app || (window.app = {}));
```

Также, есть такая вещь, как [Lifecycle hooks](https://angular.io/docs/ts/latest/guide/lifecycle-hooks.html), позволяющая обрабатывать события компонента(такие, как инициализация, изменение данных и т.п.).

[вверх](#top)
***
##Шаблон##
![Шаблон](https://angular.io/resources/images/devguide/architecture/template.png)

Мы описываем вид компонента с помощью **_шаблона_**. Шаблон - HTML-форма, говорящая Angular, как отрисовывать компонент.
Шаблон выглядит, как обычный HTML, но с некоторыми добавлениями:
>hero-list.component.html
```html
<h2>Hero List</h2>
<p><i>Pick a hero from the list</i></p>
<div *ngFor="#hero of heroes" (click)="selectHero(hero)">
  {{hero.name}}
</div>
<hero-detail *ngIf="selectedHero" [hero]="selectedHero"></hero-detail>
```

Все, что не есть HTML теги - элементы [синтаксиса шаблонов Angular 2](https://angular.io/docs/ts/latest/guide/template-syntax.html).
Обратим внимание на `<hero-detail>` тэг - кастомный тэг, маркирующий `HeroDetailComponent`.

[вверх](#top)
***
##Мета-данные##
##Привязка данных##
##Сервис##
##Директива##
##Инъекция зависимостей##