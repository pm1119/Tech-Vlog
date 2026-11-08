# Task
- 비동기 작업을 위해 있는 C#의 클래스. System.Threading.Tasks 네엠스페이스에 포함되어 있다.
- Task를 사용하면 오래 걸리는 작업이 메인 [스레드](../Software/Process/Thread/Thread.md)를 거치지 않고 병렬로 실행되기 때문에 효율성이 증가한다.
- Task를 사용하는 가장 기본적인 방법은 Task.Run() 메서드를 실행하는 것이다. 이렇게 하면 Task.Run() 메서드는 주어진 작업을 비동기적으로 실행한다.
>Task 사용 예시
```csharp
using System;
using System.Threading.Tasks;
 
Task task = Task.Run(() => 
{
	//비동기 작업 실행
});
```
- 뿐만 아니라 Task 또한 [제네릭](Generic.md)을 가질 수 있으며, 제네릭에 적힌 타입을 반환할 수 있다.
>Task<T> 사용 예시
```csharp
using System;
using System.Threading.Tasks;
 
Task<int> task = Task.Run(() => 
{
	int result = 0;
	for(int i = 0; i < 100; i++)
	{
		result += i;
	}
	return result;
});
Console.WriteLine(task.Result);
```
- Task의 상태와 완료 여부
    - Created : Task가 생성되었으나 실행 중이진 않음
    - Running : Task가 현재 실행 중
    - RanToCompletion : Task가 성공적으로 완료됨
    - Canceled : Task가 취소됨
    - Faulted : Task가 예외로 인해 완료되지 못함
    - 그 밖에도 Task.IsCompleted 속성을 통해 bool 형태로 완료되었는지 여부를 확인할 수 있다.
- Task의 예외 처리
    - Task의 예외 처리는 직접 처리되지 않으므로, try ~ catch 키워드를 통해 Task를 기다리는 코드에서 예외를 catch 해야 한다.
>Task 예외 처리 사용 예시
```csharp
using System;
using System.Threading.Tasks;
 
Task task = Task.Run(() => 
{
	//비동기 작업 실행
});

try 
{
	task.Wait();
}
catch(AggregateException ae)
{
	//예외 처리
}
```
- Task의 동시 실행 
    - 여러개의 Task를 동시 실행할 때 WhenAll 메서드를 사용하면 된다. WhenAll 메서드는 모든 Task가 완료될 때까지 대기하는 Task를 말한다.
>Task.WhenAll() 사용 예시
```csharp
using System;
using System.Threading.Tasks;
 
Task task = Task.Run(() => 
{
	//비동기 작업 실행
});
Task task2 = Task.Run(() => 
{
	//비동기 작업 실행
});
await Task.WhenAll(task1, task2);
```