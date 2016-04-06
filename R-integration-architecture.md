###Непосредственная связь с R
Действительное использование средств интеграции происходит в пакете R.call, классы которого отображены на диаграмме ниже

![r-c7acfr](https://cloud.githubusercontent.com/assets/8055513/14331740/3c12a13c-fc4f-11e5-8344-c7990bd09601.png)
<!---
@startuml

title Real R Integration

interface IRCaller {
	+ runScript(scriptName : String, rScript: ByteArrayInputStream, dataFiles: ArrayList<DataSet>) : String
	+ runScriptToGetNumber(scriptName : String, rScript: ByteArrayInputStream, dataFiles: ArrayList<DataSet>): double
	+ runScriptToGetPoint(scriptName : String, rScript: ByteArrayInputStream, dataFiles: ArrayList<DataSet>): Point
	+ runScriptToGetPoints(scriptName : String, rScript: ByteArrayInputStream, dataFiles: ArrayList<DataSet>): List<Point>
	+ runCommand(rCommand: String, dataFiles: ArrayList<DataSet>) : String
	+ runCommand(rCommand: String, jsonData: String) : String
	+ runCommandToGetNumber(rCommand: String, dataFiles: ArrayList<DataSet>) : double
	+ runCommandToGetPoint(rCommand: String, dataFiles: ArrayList<DataSet>): <Point>
	+ runCommandToGetPoints(rCommand: String, dataFiles: ArrayList<DataSet>) : List<Point>
	+ runCommandToGetNumber(rCommand: String, jsonData: String) : double
	+ runCommandToGetPoint(rCommand: String, jsonData: String): Point
	+ runCommandToGetPoints(rCommand: String, jsonData: String): List<Point>
}

class FakeR implements IRCaller {
	+ runScript(scriptName : String, rScript: ByteArrayInputStream, dataFiles: ArrayList<DataSet>) : String
	+ runScriptToGetNumber(scriptName : String, rScript: ByteArrayInputStream, dataFiles: ArrayList<DataSet>): double
	+ runScriptToGetPoint(scriptName : String, rScript: ByteArrayInputStream, dataFiles: ArrayList<DataSet>): Point
	+ runScriptToGetPoints(scriptName : String, rScript: ByteArrayInputStream, dataFiles: ArrayList<DataSet>): List<Point>
	+ runCommand(rCommand: String, dataFiles: ArrayList<DataSet>) : String
	+ runCommand(rCommand: String, jsonData: String) : String
	+ runCommandToGetNumber(rCommand: String, dataFiles: ArrayList<DataSet>) : double
	+ runCommandToGetPoint(rCommand: String, dataFiles: ArrayList<DataSet>): <Point>
	+ runCommandToGetPoints(rCommand: String, dataFiles: ArrayList<DataSet>) : List<Point>
	+ runCommandToGetNumber(rCommand: String, jsonData: String) : double
	+ runCommandToGetPoint(rCommand: String, jsonData: String): Point
	+ runCommandToGetPoints(rCommand: String, jsonData: String): List<Point>
}

class Renjin implements IRCaller {
	- {static} manager : ScriptEngineManager
	- {static} engine : ScriptEngine
	- {static} Initialize(): void
	- {static} insertData(dataFiles: List<DataSet>): void
	+ runScript(scriptName : String, rScript: ByteArrayInputStream, dataFiles: ArrayList<DataSet>) : String
	+ runScriptToGetNumber(scriptName : String, rScript: ByteArrayInputStream, dataFiles: ArrayList<DataSet>): double
	+ runScriptToGetPoint(scriptName : String, rScript: ByteArrayInputStream, dataFiles: ArrayList<DataSet>): Point
	+ runScriptToGetPoints(scriptName : String, rScript: ByteArrayInputStream, dataFiles: ArrayList<DataSet>): List<Point>
	+ runCommand(rCommand: String, dataFiles: ArrayList<DataSet>) : String
	+ runCommand(rCommand: String, jsonData: String) : String
	+ runCommandToGetNumber(rCommand: String, dataFiles: ArrayList<DataSet>) : double
	+ runCommandToGetPoint(rCommand: String, dataFiles: ArrayList<DataSet>): <Point>
	+ runCommandToGetPoints(rCommand: String, dataFiles: ArrayList<DataSet>) : List<Point>
	+ runCommandToGetNumber(rCommand: String, jsonData: String) : double
	+ runCommandToGetPoint(rCommand: String, jsonData: String): Point
	+ runCommandToGetPoints(rCommand: String, jsonData: String): List<Point>
}

class Rserve implements IRCaller {
	- {static} r : RConnection
	- {static} Initialize(): void
	+ runScript(scriptName : String, rScript: ByteArrayInputStream, dataFiles: ArrayList<DataSet>) : String
	+ runScriptToGetNumber(scriptName : String, rScript: ByteArrayInputStream, dataFiles: ArrayList<DataSet>): double
	+ runScriptToGetPoint(scriptName : String, rScript: ByteArrayInputStream, dataFiles: ArrayList<DataSet>): Point
	+ runScriptToGetPoints(scriptName : String, rScript: ByteArrayInputStream, dataFiles: ArrayList<DataSet>): List<Point>
	+ runCommand(rCommand: String, dataFiles: ArrayList<DataSet>) : String
	+ runCommand(rCommand: String, jsonData: String) : String
	+ runCommandToGetNumber(rCommand: String, dataFiles: ArrayList<DataSet>) : double
	+ runCommandToGetPoint(rCommand: String, dataFiles: ArrayList<DataSet>): <Point>
	+ runCommandToGetPoints(rCommand: String, dataFiles: ArrayList<DataSet>) : List<Point>
	+ runCommandToGetNumber(rCommand: String, jsonData: String) : double
	+ runCommandToGetPoint(rCommand: String, jsonData: String): Point
	+ runCommandToGetPoints(rCommand: String, jsonData: String): List<Point>
}

@enduml
-->

###Интерфейс для внешних классов
Для вызова необходимых функций используйте классы `*FromR` из пакета R.Facade (возможно, будут изменены на реализации общего generic). Схема их работы отображена ниже. (класс `RScriptManager` будет изменён, его действительные функции ещё не реализованы)

![r2-tqb_ry](https://cloud.githubusercontent.com/assets/8055513/14332827/0b1b9728-fc54-11e5-8a85-b536f198c635.png)
<!---
@startuml

title For external usage


class RScriptManager {
	+ {static} runScript(rScriptName: String, rScript: ByteArrayInputStream, userId: int, projectId : String) : String
	+ {static} runScript(rScriptId: String, userId: int, projectId: Script) : String
	+ {static} runScriptToGetNumber(rScriptName: String, rScript: ByteArrayInputStream, userId: int, projectId : String): double
	+ {static} runScriptToGetNumber(rScriptId: String, userId: int, projectId: Script): double
	+ {static} runScriptToGetPoint(rScriptName: String, rScript: ByteArrayInputStream, userId: int, projectId : String): Point
	+ {static} runScriptToGetPoint(rScriptId: String, userId: int, projectId: Script): Point
	+ {static} runScriptToGetPoints(rScriptName: String, rScript: ByteArrayInputStream, userId: int, projectId : String): List<Point>
	+ {static} runScriptToGetPoints(rScriptId: String, userId: int, projectId: Script): List<Point>
}

class RFacade {
	- {static} caller : IRCaller

	+ RFacade(String type): void
	+ {static} runCommand(rCommand : String, userId : int, projectId: String): String
	+ {static} runCommand(rCommand: String, jsonData: String) : String
	+ {static} runCommandToGetNumber(rCommand : String, userId : int, projectId: String): double
	+ {static} runCommandToGetNumber(rCommand: String, jsonData: String): double
	+ {static} runCommandToGetPoint(rCommand : String, userId : int, projectId: String): Point
	+ {static} runCommandToGetPoint(rCommand: String, jsonData: String): Point
	+ {static} runCommandToGetPoints(rCommand : String, userId : int, projectId: String) : List<Point>
	+ {static} runCommandToGetPoints(rCommand: String, jsonData: String): List<Point>
	+ {static} runScript(rScriptName: String, rScript: ByteArrayInputStream, userId: int, projectId : String) : String
	+ {static} runScript(rScriptId: String, userId: int, projectId: Script) : String
	+ {static} runScriptToGetNumber(rScriptName: String, rScript: ByteArrayInputStream, userId: int, projectId : String): double
	+ {static} runScriptToGetNumber(rScriptId: String, userId: int, projectId: Script): double
	+ {static} runScriptToGetPoint(rScriptName: String, rScript: ByteArrayInputStream, userId: int, projectId : String): Point
	+ {static} runScriptToGetPoint(rScriptId: String, userId: int, projectId: Script): Point
	+ {static} runScriptToGetPoints(rScriptName: String, rScript: ByteArrayInputStream, userId: int, projectId : String): List<Point>
	+ {static} runScriptToGetPoints(rScriptId: String, userId: int, projectId: Script): List<Point>
	
}

RFacade <- RScriptManager : call

IRCaller *- RFacade : < have

package " " <<Rect>> {
	class DefaultFromR {
	+ {static} runScript(rScriptName: String, rScript: ByteArrayInputStream, userId: int, projectId: String): String
	+ {static} runScript(rScriptId: String, userId: int, projectId: String): String
	+ {static} runCommand(rCommand: String, userId: int, projectId: String): String
	+ {static} runCommand(rCommand: String, jsonData: String): String
}

RFacade <- DefaultFromR : call
RScriptManager <- DefaultFromR : call

class NumberFromR {
	+ {static} runScript(rScriptName: String, rScript: ByteArrayInputStream, userId: int, projectId: String): double
	+ {static} runScript(rScriptId: String, userId: int, projectId: String): double
	+ {static} runCommand(rCommand: String, userId: int, projectId: String): double
	+ {static} runCommand(rCommand: String, jsonData: String): double
}
RFacade <- NumberFromR : call
RScriptManager <- NumberFromR : call

class PointFromR {
	+ {static} runScript(rScriptName: String, rScript: ByteArrayInputStream, userId: int, projectId: String): Point
	+ {static} runScript(rScriptId: String, userId: int, projectId: String): Point
	+ {static} runCommand(rCommand: String, userId: int, projectId: String): Point
	+ {static} runCommand(rCommand: String, jsonData: String): Point
}
RFacade <- PointFromR : call
RScriptManager <- PointFromR : call

class PointsFromR {
	+ {static} runScript(rScriptName: String, rScript: ByteArrayInputStream, userId: int, projectId: String): List<Point>
	+ {static} runScript(rScriptId: String, userId: int, projectId: String): List <Point>
	+ {static} runCommand(rCommand: String, userId: int, projectId: String): List <Point>
	+ {static} runCommand(rCommand: String, jsonData: String): List <Point>
}
RFacade <- PointsFromR : call
RScriptManager <- PointsFromR : call
}


@enduml
-->

###Использование данных

Также используется класс `RFileLinker` - диаграммы для него будут добавлены после проработки архитектуры источников данных.