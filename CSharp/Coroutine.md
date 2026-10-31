# Coroutine
- 실행을 일시 중단하고, 원하는 시점에 다시 재개할 수 있는 협력적(Cooperative) 서브루틴(Routine) 함수를 말한다.
- yield
    - 코루틴을 이해하기 위해선 yield라는 키워드를 알아야 하는데, yield는 프로그램 작동에 텀을 주기 위한 용도로 쓰인다.
    - 예를 들어, for나 while을 통해 반복을 하거나 순차적으로 데이터를 반환할 때, 값을 하나씩 호출자에게 반환하고 그 위치에 상태를 일시중지하는 것이다.
    - 반환 형식은 반드시 IEnumerable, IEnumerable<T>, IEnumerator, IEnumerator<T>, 또는 비동기(IAsyncEnumerable<T>)여야 한다.
- 코루틴의 특징
    - 일시 중단과 재개
        - 앞서 설명한 yield 키워드를 통해 실행 도중 멈추고 나중에 다시 시작할 수 있다.
    - 상태 보존
        - 중단된 시점의 지역 변수와 실행 위치(상태)가 그대로 유지된다.
    - 협력적 스케줄링
        - 운영체제가 강제로 실행을 뺏는 스레드(선점형)와 달리, 코루틴은 코드 내에서 명시적으로 제어권을 양보한다.
    - 경량성
        - 운영체제(OS) 스레드보다 생성 및 전환 비용이 훨씬 적어, 하나의 스레드 위에서 수천~수만 개의 코루틴을 동시에 실행할 수 있다.
- 이를 통해 단순히 함수를 호출하고 끝까지 실행하는 일반적인 루틴과 달리, 중간에 제어권을 다른 곳에 양보했다가 나중에 멈췄던 지점에서부터 다시 실행을 이어갈 수 있다.
- 이 덕분에 반복작업이 필요한 총기 연사나, 몬스터 스폰 등을 구현하는 데 쓰인다.
>Coroutine 사용 예시
```csharp
using System;
using System.Collections.Generic;
 
Class Sample
{
    Coroutine routine; //코루틴을 변수화할 수도 있다.

    void Start()
    {
        // Test 코루틴 실행
        //StartCoroutine(nameof(Test));
        routine = StartCoroutine(nameof(Test));
        
        // Test 코루틴 종료
        //StopCoroutine(nameof(Test));
        StopCoroutine(routine); //변수에 저장한 코루틴을 사용해 정지시키는 것도 가능
        
        // (TempManager가 호출한) 모든 코루틴 종료 
        StopAllCoroutines();
    }
    
    IEnumerator Test()
    {
        // 1초 후 아래 로직 수행
        yield return new WaitForSeconds(1f);
        
        // 1초 후 아래 로직 수행 (Time.deltaTime 영향을 받지 않음)
        yield return new WaitForSecondsRealtime(1f);  

        // 다음 FixedUpdate 호출 까지 대기 후 실행
        yield return new WaitForFixedUpdate();
        
        // 모든 렌더링 작업이 완료되어 프레임이 끝날 때까지 대기 후 실행
        yield return new WaitForEndOfFrame();  
        
        // 1프레임 후 아래 로직 수행
        yield return null;
        
        // 아래 구문이 수행되지 않고 빠져 나옴
        yield break;
        
        // {condition}이 참일 때까지 대기 후 실행
        yield return new WaitUntil(() => condition);
        
        // {isProcessing}이 거짓이 될 때까지 대기 후 실행
        yield return new WaitWhile(() => isProccessing);
        
        Debug.Log("End");
    }
}
```
- 단, 코루틴은 프레임 단위로 오직 메인 스레드 위에서 작업의 실행을 분할하여 로직을 처리한다. 단순히 프레임 단위로 작업을 수행하는 조건을 체크하며 기다릴 뿐이다. 따라서 코루틴은 작업 도중 발생하는 I/O 작업을 처리하는 비동기 처리로 간주되진 않는다.