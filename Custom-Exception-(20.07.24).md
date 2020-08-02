## 🌞 날짜
2020-07-24

## 👨‍👩‍👧‍👧 참석자
all

## 회의 내용
Custom Exception을 어떻게 정리하는 게 좋을까?
* 둔덩
  * 각 모듈에 하나의 Custom Exception
  * Server 예외와 우리가 만든 예외를 잘 구분하자
* 학성
  * Instagram, Kakao Module에서만 Custom Exception
    * 오픈소스 성격이기 때문에
    * 모듈별 예외가 터진 성격에 맞게 2개 이상의 예외를 만들자
  * web / core / admin 에서는 java 예외를 써도 된다.
* 타미
  * 각 모듈에 하나의 Custom Exception
  * 우리끼리 예외 상태 코드를 정하는 Exception
    * 실무에서 사용
* 라빈
  * 모듈 별로 Exception을 만들 되, 세분화하자
* 비밥
  * Instagam, Kakao Module : Custom Exception 필요하다.
    * 오픈소스 성격이기 때문에
  * 예외 상속 구조를 만들자
  * Client에서 예외를 받을 때 상위의 Custom Exception 예외를 받아서 사용한다.
  * 우리가 내부적으로 디버깅할 때는 하위 예외를 통해 디버깅한다.

## 결론
* 모듈 prefix를 만들자
* 각 모듈별로 enum을 관리한다 (에러 코드, 에러 메세지)
* 예외가 발생했을 때는 Enum의 raw data로 넘겨준다
* common 모듈을 만들어서 exception을 만든다 (asignee: 밥)

## 추후 과제
상태 코드 번호에 대해서 팀 컨벤션 정하기