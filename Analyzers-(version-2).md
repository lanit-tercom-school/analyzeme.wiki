Интерфейс IAnalayzer представляет собой единственную функцию, на вход которой подается набор списков точек (в реальности пока наши анализаторы будут требовать только один)

Точка представляет из себя пару (x,y).

```java
class Point<T1,T2> {
private T1 x;
private T2 y;
}

```

Возвращаемое значение представлено в виде интерфейса IResult

![@startuml class AnalyzerFactory { getAnalyzer(analyzerName:String):IAnalyzer }  interface IAnalyzer { analyze(data:List<List<Point>>):IResult }  interface IResult {  getValue():Object  toJson():String  }  class DoubleResult{ getValue():Object toJson():String }  class PointResult{ getValue():Object toJson():String }  class ListResult{ getValue():Object toJson():String }  IResult<|-- DoubleResult IResult<|-- PointResult IResult<|-- ListResult    AnalyzerFactory --> IAnalyzer  IAnalyzer-->IResult](http://cs626520.vk.me/v626520502/3386/vB-j7CuVj7Q.jpg)