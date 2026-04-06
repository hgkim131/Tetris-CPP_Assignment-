변환에 사용된 C++ 주요 특징
## 클래스와 캡슐화 (Classes and Encapsulation)
기존에 흩어져 있던 상태 변수들(grid, piece, 각종 타이머와 카운터)과 관련된 함수들을 TetrisGame이라는 하나의 class 단위로 묶었습니다.

## 접근 제어자 (Access Modifiers - public, private)
외부(main 함수 등)에서 접근해야 하는 인터페이스(UpdateDrawFrame, 생성자)는 public으로 설정하고, 게임 내부 로직에 쓰이는 함수와 변수들은 private으로 감추어 외부 간섭을 차단했습니다.

## 생성자 (Constructor)
InitGame()과 같이 명시적으로 호출해야 했던 초기화 코드를 클래스의 생성자(TetrisGame())에 넣어 객체가 생성될 때 자동으로 초기화되도록 구성했습니다.

## 참조자 (References - &)
C언어에서 변수의 값을 변경하기 위해 포인터(*detection, &detection)를 매개변수로 사용했던 부분을 C++의 참조형(Reference type, 예: bool& det)으로 변경했습니다. 이로 인해 함수 내부 코드와 호출부의 형태가 훨씬 직관적이고 안전해졌습니다.

## 3 전역/정적 변수의 제거
static int level = 1;, static GridSquare grid[...] 등으로 선언되어 한 번만 생성되게 묶어두었던 변수들을 모두 클래스의 '멤버 변수'로 전환하여, TetrisGame 객체가 여러 개 생성되더라도 상태가 꼬이지 않도록 독립시켰습니다. (단, 상수값은 static constexpr로 클래스 내부에 고정했습니다.)

## typedef enum 단순화
C언어에서 enum을 쓸 때 필수였던 typedef를 제거하고 바로 enum GridSquare 형식으로 간결하게 선언했습니다.
