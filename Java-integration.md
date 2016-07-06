**Способ 1. Коммуникация через Runtime класс**
Используем Runtime класс, чтобы запустить процесс Matlab, с которым общаемся посредством потоки ввода и вывода.

**Main.java. Сегмент 1**
```cpp

import matlabRuntimeInterface.*;

public class Main 
{

	public static void main(String[] args)
	{
		Engine engine = new matlabRuntimeInterface.Engine();
		try 
		{
			engine.open("notepad.exe");
			System.out.println(engine.getOutputString(500));
			engine.evalString("A = gallery(’lehmer’,10);");
			engine.evalString("f = ones(10,1);");
			engine.evalString("pcg(A,f,1e-5)");
			System.out.println(engine.getOutputString(500));
			engine.close();
		}
		catch (Exception e) 
		{
		}

		System.out.println("Hello");
	}
}
```