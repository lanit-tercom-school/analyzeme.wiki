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

Или

![@startuml class AnalyzerFactory { getAnalyzer(analyzerName:String):IAnalyzer }  interface IAnalyzer { analyze(data:List<List<Point>>):IResult } interface IResult<T> {  getValue():T  toJson():String  }  class DoubleResult { getValue():Double toJson():String }  class PointResult { getValue():Point toJson():String }  class ListResult { getValue(): List<Point> toJson():String }  IResult <|-- DoubleResult: <Double> IResult<|-- PointResult: <Point> IResult<|-- ListResult: <List<Point>>   AnalyzerFactory --> IAnalyzer  IAnalyzer-->IResult @enduml](http://www.plantuml.com/plantuml/img/VPB1QiCm38RlVWeTqqDUm0JJGIbiZ36sihkQQYNWsc0hXwxRkq-rdTRPkbs2vL__vrzsbf4ny7Yme5HlCKQuSsYF7nJMsBCFHpY1sXDFkmsMnHCUIBzo6Dn-eUyd6TGN26bmJE4TUuAh8fpYRNR8g1-7o5twF7lfDqOmBnH7osV8Z96tkuqHI4hpXdQaPg4tKh9_YDv9aSD0YP27MVbnQwbWJpDlbdxxQtjATjETb7-zvz5kMg4Q-W_2T17TPzlEPj3GvT9CFQcboYaT1LqtNCE8Nb-wdFRpmTlMLCy6wh8MeJ2LMfBRoL_p3G00)