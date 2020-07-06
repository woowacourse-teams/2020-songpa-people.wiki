- [x] 지역에 있는 가게 정보 가져올 수 있는지 확인
- [x] 요청, 응답 정리
- [x] 요금
- [x] (Optional) 다른 API에 비해 좋은 점, 혹은 우려되는 점
  * (-) 카테고리화된 게 우리 서비스와 딱 맞지 않음 (카페/식당으로 분류가 안됨)
  * (-) 위치 기반 가게 정보를 검색할 수 없고, ㅇㅇ동 맛집 이런 식으로 검색해야 해서 누락되는 가게가 존재할 것 같다.

# Naver 지도 Web API

[검색 > 지역 API](https://developers.naver.com/docs/search/local/)

### 요금

 25,000/일



### 기능

네이버 지역 서비스에 등록된 지역별 업체 및 상호 검색 결과를 출력해준다.



### 요청

```js
GET v1/search/local.{format} HTTP/1.1
Host: openapi.naver.com
Header : "X-Naver-Client-Id: {애플리케이션 등록 시 발급받은 client id 값}"
"X-Naver-Client-Secret: {애플리케이션 등록 시 발급받은 client secret 값}"
```



### 응답

* res
  * channel
    * 검색 관련 정보
  * item
    * 검색된 가게 관련 정보

**channel**

|     Name      |   Type   |                         Description                          | 기타 |
| :-----------: | :------: | :----------------------------------------------------------: | ---- |
|      rss      |    -     | 디버그를 쉽게 하고 RSS 리더기만으로 이용할 수 있게 하기 위해 만든 RSS 포맷의 컨테이너이며 그 외의 특별한 의미는 없다. |      |
|    channel    |    -     | 검색 결과를 포함하는 컨테이너이다. 이 안에 있는 title, link, description 등의 항목은 참고용으로 무시해도 무방하다. |      |
| lastBuildDate | datetime |                 검색 결과를 생성한 시간이다.                 |      |
|     total     | integer  |             검색 결과 문서의 총 개수를 의미한다.             |      |
|     start     | integer  |         검색 결과 문서 중, 문서의 시작점을 의미한다.         |      |
|    display    | integer  |                 검색된 검색 결과의 개수이다.                 |      |

**item(xml)/items(json)**

| Name        | Type    | Description                                                  | 기타                                                         |
| ----------- | ------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| category    | string  | 검색 결과 업체, 기관의 분류 정보를 제공한다.                 | - 정형화된 포맷은 없는 것 같음 <br/> - (ex. 냉면/육류, 고기요리/이탈리아음식/한식) |
| item/items  | -       | XML 포멧에서는 item 태그로, JSON 포멧에서는 items 속성으로 표현된다. 개별 검색 결과이며 title, link, description, telephone, address, mapx, mapy를 포함한다. |                                                              |
| title       | string  | 검색 결과 업체, 기관명을 나타낸다.                           |                                                              |
| link        | string  | 검색 결과 업체, 기관의 상세 정보가 제공되는 네이버 페이지의 하이퍼텍스트 link를 나타낸다. |                                                              |
| description | string  | 검색 결과 업체, 기관명에 대한 설명을 제공한다.               | - (ex. 연탄불 한우갈비 전문점)                               |
| telephone   | string  | 검색 결과 업체, 기관명의 전화번호를 제공한다.                |                                                              |
| address     | string  | 검색 결과 업체, 기관명의 주소를 제공한다.                    |                                                              |
| roadAddress | string  | 검색 결과 업체, 기관명의 도로명 주소를 제공한다.             |                                                              |
| mapx        | integer | 검색 결과 업체, 기관명 위치 정보의 x좌표를 제공한다. 제공값은 카텍좌표계 값으로 제공된다. 이 좌표값은 지도 API와 연동 가능하다. | -카텍좌포계 <br/> - 네이버 지도 API 연동 가능                |
| mapy        | integer | 검색 결과 업체, 기관명 위치 정보의 y좌표를 제공한다. 제공값은 카텍 좌표계 값으로 제공된다. 이 좌표값은 지도 API와 연동 가능하다. | - 카텍좌포계 <br/> - 네이버 지도 API 연동 가능               |