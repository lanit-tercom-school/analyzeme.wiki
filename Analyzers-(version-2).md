Интерфейс IAnalayzer представляет собой единственную функцию, на вход которой подается набор массивов точек (в реальности пока наши анализаторы будут требовать только один)

Точка представляет из себя пару (x,y).

```java
class Point<T1,T2> {
private T1 x;
private T2 y;
}

```

Возвращаемое значение представлено в виде интерфейса IResult

![@startuml class AnalyzerFactory { getAnalyzer(analyzerName:String):IAnalyzer }  interface IAnalyzer { analyze(data:List<Point[]>):IResult }  interface IResult {  toJson():String  }  class DoubleResult{ toJson():String }  class PointResult{ toJson():String }  class ListResult{ toJson():String }  IResult<|-- DoubleResult IResult<|-- PointResult IResult<|-- ListResult    AnalyzerFactory --> IAnalyzer  IAnalyzer-->IResult](http://cs626520.vk.me/v626520502/337f/i1zMLxseWNU.jpg)