
## C++ name space 쓰는 이유
cout을 쓸라면 원래 항상 std::cout 이렇게 부모를 다 써줘야 하는데, 이게 귀찮다. 그래서 나온 것이 namespace라는 개념이다. 그래서 namespace에서 std를 정의해주면, 매번 그걸 다시 써주지 않아도 된다...
그리고 C++에서 printf() 찍는 방식이 특이한데, 그 이유는 출력하는게 모니터만 있는게 아니고, 다른 기기들도 있을 수 있기 때문에, 출력을 스트림 소켓으로 관리하여 객체지향적으로 OS에게 '이러이러한 것을 출력해주세요'라고 요청해주는 느낌으로 printf()의 기능을 구현하기 때문이다.

## C++
- cpp에서는 이미 알려진 헤더파일에 대해서는 .h 를 생략한다. 
- 화면에 출력되는 모든 정보를 관장하는 클래스는 C view 클래스이다.
- cpp에는 STL(Standard Template Library)가 있는데, 이 라이브러리에는 타입 독립적인 자료구조와 알고리즘을 사용하는 일반화 프로그래밍(Generic programming) 개념을 구현하기 위한 다양한 코드들이 포함되어 있다.
-- vetor/deque: 크기가 자동으로 동적 할당되는 배열
-- list/forward_list: 양방향/단방향 연결리스트. 임의 위치 참조 불가
-- set/multiset: 정렬이 가능한 객체들을 담기 위한 container
-- map/multimap: set과 거의 비슷하나 객체만 저장하는 것이 아니라 정렬 가능한 key와 그 key가 가리키는 객체의 pair로 저장된다. map은 primary key를 요구하며 multimap은 그렇지 않다.
-- unordered_set/unordered_multiset/unordered_map/unordered_multimap: 위의 set, multiset, map, multimap과 개념적으로 유사하나 red-black tree 대신 hash를 이용하여 구현되어 시간복잡도도 hash의 특성을 따른다.
-- stack/queue/priority_queue: 위 컨테이너들을 이용하여 스택, 큐, 우선순위 큐를 위한 인터페이스를 제공한다. 컨테이너 어댑터에 속하며 컨테이너는 아니다.
- c에서 malloc() free()는 cpp에서 new() delete()로 함수이름만 바뀌었다. 
- cpp에서는 다수의 부모클래스로부터 다중 상속을 받을 수 있기는 한데, 기능의 중복이 일어나는 경우가 많기 때문에 거의 쓰지 않는 것이 맞다. 상속은 하나의 부모클래스로부터만 받는 것이 깔끔하게 떨어진다.
- 클래스를 전달해주려면 동시에 여러개를 전달해줘야 하는 필요가 발생한다. 그래서 C언어에서는 포인터로 하나의 주소만 보내서 보냈었는데, cpp에서는 참조변수라는 것을 만들어서 이 문제를 해결했다.
- cpp에서 문자열에 대한 + 연산은 두 문자열을 붙이라는 의미로 받아들인다.
- c는 함수를 실행하면 띡! 하고 끝이 나는 구조이지만, cpp은 몇몇 함수들은 만약 함수를 실행했다면 그것이 실행되었다는 대답을 요구하게 된다. 만약 실행을 했다는 보고를 해주지 않으면 warning message로 "반환값이 무시되었다"는 메세지가 뜬다.


## SDK와 nfc 방식의 스타일 차이
sdk방식에서는 main()함수를 바탕으로 실행되는 것이다.(지금까지 우리가 써왔던 방식)
nfc방식에서는 main()함수 없이 메세지가 발생할 때마다 처리해주는 방식으로 실행된다.

## Visual Studio 22
- 솔루션(.sln) 파일
  - vcxproj 파일
  - vcxproj.user : 권강현의 로그인 정보에 관한 파일
    - .cpp

## Visual Studio 19
- 無
  - dws 파일
  - dsp
    - .cpp


