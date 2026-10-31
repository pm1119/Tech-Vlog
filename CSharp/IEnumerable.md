# IEnumerable
- [List](DataStructure/List.md), [Stack](DataStructure/Stack.md), [Queue](DataStructure/Queue.md)와 같은 컬렉션에 반복이 필요한 경우 사용되는, System.Collections 네임스페이스에 속한 인터페이스다.
- C#의 모든 컬렉션이 이를 상속하며, foreach 문을 쓸 수 있게 해준다.
- 다만 보통은 GetEnumerator() 함수를 통해 [IEnumerator](IEnumerator.md) 객체를 반환할 수 있게 해준다.
- 그래도 사용자가 직접 IEnumerable을 구현할 시, 클래스를 따로 만들지 않고 yield return 키워드를 사용하면 컴파일러가 반복기(Iterator)를 자동으로 생성해 준다.
>IEnumerable 사용 예시
```csharp
using System;
using System.Collections.Generic;
 
public IEnumerable<int> GetNumbers()
{
    yield return 1;
    yield return 2;
    yield return 3;
}
```