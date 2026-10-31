# IEnumerator
- System.Collections 네임스페이스에 속한 반복자 인터페이스로, [코루틴](Coroutine.md)의 흐름을 제어하거나 컬렉션의 요소를 탐색하는 데 사용하며, 특히 코루틴의 사용에 있어서 알파이자 오메가라고 할 수 있다. 
- [코루틴](Coroutine.md)의 메커니즘은 IEnumerator와 MoveNext() 함수를 통해 이뤄진다.
- 핵심 구성 요소
    - Current
        - 현재 위치에 있는 데이터를 반환하는 읽기 전용 프로퍼티.
    - MoveNext()
        - 다음 요소로 이동한다. 다음 요소가 있으면 true, 없으면 false를 반환한다.
    - Reset()
        - 열거자의 위치를 초기 상태(첫 번째 요소 이전)로 되돌린다.