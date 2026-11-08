# switch when 
- when 키워드는 switch 문의 case 레이블에서 추가적인 Boolean 조건을 검사하는 데 주로 사용되는 가드 키워드로, case 키워드로 이뤄지는 패턴 매칭 뒤에 when 조건식을 붙여 패턴이 일치하더라도 추가 조건이 참일 때만 true를 반환하도록 한다. 이를 통해 복잡한 if-else 중첩문을 깔끔한 패턴 매칭 구문으로 바꿀 수 있다.
>switch when 사용 예시
```csharp
class Program
{
	static void Main(string[] args)
	{
		int obj = 42;

        switch (obj)
        {
            case int n when n < 0:
                Console.WriteLine($"음수 정수: {n}");
                break;
            case int n when n > 0:
                Console.WriteLine($"양수 정수: {n}");
                break;
            case int n:
                Console.WriteLine("숫자 0");
                break;
            case string s when s.Length > 5:
                Console.WriteLine($"긴 문자열: {s}");
                break;
            default:
                Console.WriteLine("기타 타입");
                break;
        }
	}
}
```
- switch 문뿐만 아니라, C# 8.0부터 도입된 switch 식에서도 when 절을 사용할 수 있다.
>switch when 사용 예시
```csharp
class Program
{
	static void Main(string[] args)
	{
		int number = 15;

        string result = number switch
        {
            > 0 and < 10 => "1부터 9 사이",
            int n when n >= 10 && n < 20 => "10부터 19 사이 (when 사용)",
            _ => "기타 범위"
        };

        Console.WriteLine(result); // 10부터 19 사이 (when 사용) 출력
	}
}
```