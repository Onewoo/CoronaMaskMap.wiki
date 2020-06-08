# CoronaMaskMap
## 프로젝트 소개
* Andorid Studio를 통해 개발
* 주소를 검색하여 주변에 있는 약국 리스트 출력
* 구글맵을 통해 주변에 있는 약국 마커로 표시
* 웹뷰를 통해 코로나19 현황 조회

## 구현내용
[MainActivity](page_MainActivity)

[SplashActivity](page_SplashActivity)

[BackPressCloseHandler](page_BackPressCloseHandler)

[Search](page_search)

[Home](page_home)

[WebView](page_webView)

## 사용한 API
#### 공공데이터포털에서 마스크 판매처 정보 Api 사용 https://www.data.go.kr/dataset/15043025/openapi.do (참고 문서:https://app.swaggerhub.com/apis-docs/Promptech/public-mask-info/20200307-oas3#/)

Json으로 데이터가 생성되어있고 좌표기준으로 사용함
code:식별코드, name:판매처 명, addr: 주소, type: 01=약국 02:우체국 03:농협, lat:위도, lng:경도, stock_at:입고시간, remain_stat: 재고상태, created_at:데이터 생성 일으로 이루어지고 위도 경도만 double형으로 이루어짐    
(api 요청방법  예로 https://8oi9s0nnth.apigw.ntruss.com/corona19-masks/v1/storesByGeo/json?lat=34&lng=125&m=5000 에서
8oi9s0nnth.apigw.ntruss.com/corona19-masks/v1/storesByGeo/json?  lat(위도:34)를 입력 & lng(경도:125)입력 & m(주변 거리:5000) 형식으로 요청하여 데이터를 파싱할수있음)

#### Google 클라우드플랫폼에서 Maps SDK for Android api사용 https://www.data.go.kr/dataset/15043025/openapi.do

## 사용한 오픈소스
(https://square.github.io/retrofit/)

(https://github.com/ictechgy/MaskRadar) 

(https://github.com/wonderful-coding-life/sample-mask)

(https://github.com/whdlscjf97/Covid19_MaskFinder)

(https://github.com/psy1064/CoronaClinicMap)

(https://link2me.tistory.com/1704)

(https://mainia.tistory.com/736)

(https://recipes4dev.tistory.com/149)


