# foreach
- 반복문의 일종으로, 배열이나 컬렉션의 각 요소들을 순차적으로 열거하는 데 사용하며 이 때문에 for 반복문과 달리 값을 대입할 수 없다.
>foreach 사용 예시
```csharp
using System;
using System.Collections.Generic;
 
namespace Sample
{
    class Sample
    {
        static void Main()
        {
            var numbers = new List<int> { 10, 20, 30 };

            foreach (var num in numbers)
            {
                Console.WriteLine(num);
            }
        }
    }
}
```