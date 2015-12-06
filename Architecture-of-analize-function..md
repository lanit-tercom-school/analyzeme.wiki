# Архитектура анализаторов
Архитектура класса функций анализаторов основывается на паттерне Factory.
Описание паттерна Factory c примером http://www.tutorialspoint.com/design_pattern/factory_pattern.htm
### Краткое описание реализации патерна в нашем проекте
В проекте есть интерфейс AnalyzeFunction, который описывает все функции анализаторы,фабрика AnalyzeFunctionFactory и классы функций анализаторов.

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
//Создаем объект класса GlobalMinimum.
       AnalyzeFunction function3 = testFactory.getFunction("GlobalMinimum");
//Пытаемся передать фабрике значение UnrealFunction.
       AnalyzeFunction function4 = testFactory.getFunction("UnrealFunction");
//Получаем ошибку:  param ''functionType'' has illegal value. ''UnrealFunction'' isn't name of real class.

    }
 }
```


