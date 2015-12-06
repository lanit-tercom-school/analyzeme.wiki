# Архитектура анализаторов
Архитектура класса функций анализаторов основывается на паттерне Factory.
Описание паттерна Factory c примером http://www.tutorialspoint.com/design_pattern/factory_pattern.htm
### Краткое описание реализации патерна в нашем проекте

![](http://www.plantuml.com/plantuml/img/ZP6nIWD1443x-Oef8_5-G2mYWOY5dPrORFOcOM5lDjpEePSeM8Yjlt8Mug4_CVT7heOBv42IRfZXFHxC98effIeyW3ZnX5DlOgI86LwmyMvDEAlOYWiCO7zlV_jwJVrwPgo4ijx0U7309Ka_ZwAKZfSxrqszeXDuGhXYeN9XB0srk074iMF1gV5sb8TgdkfkxqvtK-Bxf4iVviPVcmTNLCLHu1xd-6XkM7d-cENXdhFzX3FidlN3wBUs-gbDzwfjztQGtMPiMMqEmvuMaltpZcHvIOxtv6hrInkO4EVfpJy0)

В проекте есть:

1.Интерфейс `AnalyzeFunction`, который описывает общую структуру всех функции-анализаторов. (Пока в у фунции-анализатора обязательно должен быть только метод `int Calc(double [],double [])`)

2. Фабрика `AnalyzeFunctionFactory` 

3. Классы функций-анализаторов. 

Чтобы создать создать объект класса функции-анализатора(Например `GlobalMaximum`):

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


