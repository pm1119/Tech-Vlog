# IDisposable(using & Dispose)
- dispose라는 단어에 걸맞게 메모리를 지우는 역할을 맡는 C#의 인터페이스.
- C#은 [가비지 컬렉터](../Software/GarbageCollector.md)를 가지고 있어 자동으로 사용하지 않는 메모리를 제거하지만, 
    - 관리되지 않는 리소스를 인식할 수 없다는 점
    - 개발자가 동작을 지시하는 것이 아니기 때문에 어느 시점에 메모리 해제가 발생하는지 알 수 없다는 점
    - 가비지 컬렉터가 자주 발생하면 오버헤드로 인한 비용이 증가한다는 점 등으로 인해 원하는 시점에 메모리를 부담없이 사용할 수 있도록 IDisposable을 통한 Dispose()를 구현한다.
>Dispose 사용 예시
```csharp
using System;
using System.Collections.Generic;
 
namespace Sample
{
    class Test : IDisposable
    {
        public void Print()
        {
            Console.WriteLine("Print");
        }

        public void Dispose()
        {
            Console.WriteLine("Dispose");
        }
    }

    class Program
    {
        static void Main()
        {
            
        }
    }
}
```
- 그러나 여기에 맹점이 하나 발생한다. 위에서 Test 객체를 생성 후 그대로 진행한다면 Dispose()는 발동하지 않는다. Test 객체를 언제까지 사용할 것인지 알려주지 않았기 때문이다. 이렇게 해당 객체를 어디부터 어디까지를 사용해줄지 명시하는 데 쓰이는 키워드가 바로 using이다. 
>Dispose & using 사용 예시
```csharp
using System;
using System.Collections.Generic;
 
namespace Sample
{
    class Test : IDisposable
    {
        public void Print()
        {
            Console.WriteLine("Print");
        }

        public void Dispose()
        {
            Console.WriteLine("Dispose");
        }
    }

    class Program
    {
        static void Main()
        {
            using(Test t = new Test())
            {
                t.Print();
            }//using 키워드를 씀으로서 이 중괄호까지만 Test 객체를 사용한다는 것을 명시했기 때문에 Dispose()가 발동될 수 있는 것.
        }
    }
}
```