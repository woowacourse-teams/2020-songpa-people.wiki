# 라빈과 타미의 삽질 공유기



### ``` JUnit5 ``` ```@SpringBootTest```에서 ```@Autowired``` 전에 멤버변수 초기화한다.

**상황**

```KakaoProperties```를 주입받는 ```KakaoPlaceCaller```를 Test에서 사용하고자 함

(```KakaoProperties```,``` KakaoPlaceCaller``` : Bean)



**기존 코드 (오류)**

```java
@SpringBootTest
class KakaoTest {
    @Autowired
    private KakaoProperties kakaoProperties; // (1)

    private KakaoPlaceCaller kakaoPlaceCaller = new KakaoPlaceCaller(kakaoProperties); // (2)
    
    
    @Test
    void test() {
        // do something
    }
```



**기대한 실행 순서**

(1) -> (2)



**실제 실행 순서**

(2) -> (1) 

* ```KakaoPlaceCaller```에서 ```KakaoProperties```이 null이여서 오류 발생

![image](https://user-images.githubusercontent.com/37133536/87433124-e8cb1600-c623-11ea-980f-2b5c90984f4b.png)


  

**수정한 코드**

```java
@SpringBootTest
class KakaoTest {
    @Autowired
    private KakaoProperties kakaoProperties;
    private KakaoPlaceCaller kakaoPlaceCaller;
    
    @BeforeEach()
    void setUp() {
    	kakaoPlaceCaller = new KakaoPlaceCaller(kakaoProperties);
    }
```

혹은

```java
@SpringBootTest
class KakaoTest {
    @Autowired
    private KakaoPlaceCaller kakaoPlaceCaller;
    ..
}
```




---

추가적으로 공유하고 싶은 내용 !

### Bean 초기화 전에 멤버변수 초기화된다.

```java
class KakaoPalceCaller {
    private KakaoProperties kakaoProperties;
    private int number = 1; // (2)
    private final String kakaoApiKey = kakaoProperties.getKey(); // (3)

    public KakaoPlaceCaller(KakaoProperties kakaoProperties) { // (1)
        this.kakaoProperties = kakaoProperties; // (4)
    }
```

생성자를 초기화하기도 전에 멤버변수 초기화를 진행한다!



아래와 같이 사용하자.

```java
class KakaoPalceCaller {
    private int number = 1; // (2)
    private final KakaoProperties kakaoProperties;
    private final String kakaoApiKey;

    public KakaoPlaceCaller(KakaoProperties kakaoProperties) { // (1)
        this.kakaoProperties = kakaoProperties; // (3)
        this.kakaoApiKey = kakaoProperties.getKey(); // (4)
    }
```

