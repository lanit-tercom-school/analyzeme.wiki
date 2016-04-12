Интерфейс IAnalayzer представляет собой единственную функцию, на вход которой подается набор DataSet - ов (в реальности пока наши анализаторы будут требовать только один)

DataSet будет иметь функцию извлечения списка точек.

Точка представляет из себя пару (x,y).

```java
class Point<T1,T2> {
private T1 x;
private T2 y;
}

```

![@startuml class AnalyzerFactory { getAnalyzer(analyzerName:String):IAnalyzer }  interface IAnalyzer { analyze(data:List<DataSet>):String }  note left of IAnalyzer : returning String should\nhave a JSON object in it   class GlobalMax { analyze(data:List<DataSet>):String }  class GlobalMin { analyze(data:List<DataSet>):String }  class LinearRegressionAnalyzer { analyze(data:List<DataSet>):String }  IAnalyzer <|-- GlobalMax IAnalyzer <|-- GlobalMin IAnalyzer <|-- LinearRegressionAnalyzer AnalyzerFactory --> IAnalyzer DataSet <--IAnalyzer    class DataSet { ...  File file  getPoints():List<Point> }](http://cs626520.vk.me/v626520502/330d/LUDkbrvBOx8.jpg)