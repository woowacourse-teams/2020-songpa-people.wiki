## 🌞 날짜
2020-07-24

## 👨‍👩‍👧‍👧 참석자
all

## 회의 내용
- #53 이슈는 로직을 좀 더 보완한 후 나중으로 미루기를 하면 어떨까? 시간부족
- kakao-api 모듈은 오픈소스 성격을 생각해서 중복된 데이터를 내부에서 필터링 한 후 외부로 전달한다
- scheduler모듈에 통합테스트를 만들어서 테스트 커버리지 올리기
- core모듈에서 repository 테스트하기(끝)

### @Transactional을 어디에 달아요?
* 제일 첫 서비스(web → 컨트롤러랑 딱 붙어있는 service)
* 테스트 코드 메서드에는 달지 말자
  * 테스크 코드는 성공하는데, 실제 상황에서는 동작하지 않는 상황이 있다.
* @DataJpaTest 지양하자

### dto ↔ Entity Convertor - Util일까?
* Factory method로 만들자

### aggregate로 하나의 repository만 사용할까?
(서비스에 레포지토리가 점점 늘어나는경우 어떻게 해결할 것인가?)
- 각 엔티티별로 따로 만들어도 된다.
- 외부 모듈에서 레포지토리를 여러개를 가져가게 된다면 도메인 서비스의 도출을 고려해봐야 한다.

### EqualsAndHashCode - lombok으로 생성 시 test coverage 문제
(EqualsAndHashCode를 롬복으로 만들었을 때 jacoco 커버리지를 낮추느냐 아니면 사용하지 않는 테스트 코드를 만들어서 커버리지를 올리는가?)
- 롬복으로 정의한 메서드는 테스트 커버리지에 포함 안되니까 진짜 필요하면 @Override 해서 사용하자
    - 팀 컨벤션: 롬복은 코드를 숨기니까 테스트 코드에서 객체 비교가 필요할때 객체 성격을 보고 상황에 따라 몇개의 필드만 비교하는 식으로 하자
- EqualsAndHashCode / toString / AllArgsConstructor 를 조심하자

### Custom Exception을 어떻게 정리하는 게 좋을까?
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

* 결론
  * 모듈 prefix를 만들자
  * 각 모듈별로 enum을 관리한다 (에러 코드, 에러 메세지)
  * 예외가 발생했을 때는 Enum의 raw data로 넘겨준다
  * common 모듈을 만들어서 exception을 만든다 (asignee: 밥)

### 추후 과제
상태 코드 번호에 대해서 팀 컨벤션 정하기