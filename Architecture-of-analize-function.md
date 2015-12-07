# Архитектура анализаторов
Архитектура класса функций анализаторов основывается на паттерне Factory.
Описание паттерна Factory c примером http://www.tutorialspoint.com/design_pattern/factory_pattern.htm
### Краткое описание реализации патерна в нашем проекте:

![](http://www.plantuml.com/plantuml/img/ZP71IiD0443lynLphDJyWFHG4IeUl7ahFKmtsxAmcIt919lMGW_YrL-91p7eJqp-oCMIGWFIteOPtkF1Z0kXNChC0uWJR_6MoRkDnKd9HbnW0EEfAFxsrSPswmaP2NcrXM7lW4ihtJme97UyFBgUgfMzWXt20ulD5sHiNujRG1mw5hmZRmPfAEUnQJgxFawHxvBkVPYJVwIroyhi8l24StmnrwySlIHfUERaDE46sxr-alveerzQjs_QjEzdsKF6WTNwFEpjGf9_tX4jhz7n4LsDVciDOyjfVEul)

**В проекте есть:**

1.Интерфейс `AnalyzeFunction`, который описывает общую структуру всех функции-анализаторов. (Пока в у фунции-анализатора обязательно должен быть только метод `int Calc(double [],double [])`)

2. Фабрика `AnalyzeFunctionFactory` 

3. Классы функций-анализаторов. 

**Чтобы создать создать объект класса функции-анализатора(Например `GlobalMaximum`):**

1.Создать фабрику.

2.При создании объекта типа `AnalyzeFunction` вызывать метод `getFunction(string FunctionType)` у фабрики, где `FunctionType` -это имя анализатора.

3.Пользоваться  функцией-анализатором.

### Пример использования фабрики
```cpp
public class Example {

    public static void main(String args[]) {
//создаем фабрику.
        AnalyzeFunctionFactory testFactory = new AnalyzeFunctionFactory();
//Пытаемся передать фабрике значение null.
       AnalyzeFunction function1 = testFactory.getFunction(null);
//Получаем ошибку: param ''functionType'' has illegal value.( Null is illegal value).
//Создаем объект класса GlobalMaximum.
       AnalyzeFunction function2 = testFactory.getFunction("GlobalMaximum");
//Все хорошо.function2 можно пользоваться.
//Создаем объект класса GlobalMinimum.
       AnalyzeFunction function3 = testFactory.getFunction("GlobalMinimum");
//Все хорошо.function3 можно пользоваться.
//Пытаемся передать фабрике значение UnrealFunction.
       AnalyzeFunction function4 = testFactory.getFunction("UnrealFunction");
//Получаем ошибку:  param ''functionType'' has illegal value. ''UnrealFunction'' isn't name of real class.

    }
 }
```


