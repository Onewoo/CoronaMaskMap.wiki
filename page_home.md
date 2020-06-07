# home디렉토리

### corona_item
데이터를 넣을 자바 객체생성

### CoronaApi
공공데이터 api를 받아 corona_item객체에 넣어줌

### home_fragment
Gps권한을 받아 현재위치를 찾는 구글맵을 구현하고

corona_list를 받아 corona_item객체에 넣어서 주변 마스크판매점을 마커로 등록

버튼 클리너를 이용하여 마커를 누루면 마커정보를 Toast의 LONG으로 3.5초 보여줌