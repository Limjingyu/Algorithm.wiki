## Google Safe Browsing API
### 개요
- 세이프 브라우징은 안전하지 않은 웹 리소스 목록에 대한 URL을 확인할 수있게 해주는 Google 서비스
- 가격
  - 무료
- 조회가능 횟수
  - 단일 POST요청으로 최대 500 개의 URL을 질의 가능
  - 하나의 API_KEY로 24 시간 동안 최대 10,000 개의 클라이언트 요청 가능
- [API developer](https://developers.google.com/safe-browsing/v4/)

### 목표
> 우리 프로젝트에서는 trace후 최종 목적지의 IP가 Black Seed IP로 등록되어 있는 경우에 현재의 url과 domain을 black으로 판단한다. 이런 제한에서 벗어나 추가적으로 blackUrl을 검출할 수 있는 환경을 Google Safe Browsing을 통해 구축하고자 한다.

### API_KEY 발급 절차
1. google계정 등록 및 로그인
2. Google 개발자 콘솔 프로젝트 생성
3. API_KEY 발급 신청
4. 'safe browsing API' 활성화 <br/>
[-> 상세 가이드](https://developers.google.com/safe-browsing/v4/get-started)

### Google Safe Browsing : updateAPI
- 개요
  - Local Database와 Arcus Cache에 해시 된 blackUrl 목록을 정기적으로 갱신/저장하여 사용하는 방식
  - 캐시에서 1차로 확인 후 blackUrl일 가능성이 있는 url만을 API요청을 보냄으로써 빠르고 효율적으로 검출
  - HTTP POST 메소드를 사용하며 요청/응답 형식은 JSON을 사용
- Local Database 구축
  - MySQL을 사용
  - 테이블 구조
    - sb_master
      - id : index
      - threat_type : MALWARE/SOCIAL_ENGINEERING
      - state : update후 checksum계산에 사용
      - fetch_available_time : 다음 fetch가능 시간
      - status : 서버간 동기화를 위한 
    - sb_malware / sb_social_engineering
      - raw_hash : hash값 저장
~~~
CREATE TABLE sb_master (
	id int(11) NOT NULL AUTO_INCREMENT,
	threat_type varchar(30) NOT NULL,
	state varchar(255) NOT NULL,
	fetch_available_time datetime,
	status int(11) NOT NULL default '0',
	PRIMARY KEY (id)
);
INSERT INTO sb_master (threat_type, state, fetch_available_time) VALUE ('MALWARE', '', NOW());
INSERT INTO sb_master (threat_type, state, fetch_available_time) VALUE ('SOCIAL_ENGINEERING', '', NOW());

CREATE TABLE sb_malware (
	raw_hash varbinary(32)
);
CREATE TABLE sb_social_engineering (
	raw_hash varbinary(32)
);
~~~
- threatListUpdate API
  - blackUrl에 대한 정보를 정기적으로 얻어와 Database와 Arcus Cache 데이터를 갱신
  - API URL : `https://safebrowsing.googleapis.com/v4/threatListUpdates:fetch?key=API_KEY`
  - 간략 시나리오
    1. threatType을 기준으로 Database에서 state 정보를 추출
    2. requestBody를 생성하여 API HTTP 통신 요청
    3. responseBody에서 rawhash, clientState, checksum 정보 추출
    4. checksum 이 일치한다면 Database, Arcus Cache정보 갱신
  - [상세정보(작성중)]()
- fullHashes API
  - UrlHashing값이 Arcus Cache에 존재할 경우 blackUrl인지 확인
  - API URL : `https://safebrowsing.googleapis.com/v4/fullHashes:find?key=API_KEY`
  - 간략 시나리오
    1. url 정규화, pattern생성, hashing
    2. Arcus Cache와 해시된 url 정보를 비교
    3. 중복된 해시정보가 있을 경우, requestBody를 생성하여 API HTTP 통신 요청
    4. responseBody의 hash정보와 'a'에서 생성한 ulrHashing정보 비교
    5. 일치할 경우 BlackUrl로 판단
  - [상세정보(작성중)]()

---

_참고자료_ <br/>
[safe browsing](https://developers.google.com/safe-browsing/v4/) <br/>
[safe browsing groups](https://groups.google.com/forum/#!forum/google-safe-browsing-api) <br/>
[safe browsing github](https://github.com/google/safebrowsing) <br/>