### 개요
- 세이프 브라우징은 안전하지 않은 웹 리소스 목록에 대한 URL을 확인할 수있게 해주는 Google 서비스
- 가격
  - 무료
- 조회가능 횟수
  - 단일 POST요청으로 최대 500 개의 URL을 질의 가능
  - 하나의 API 키로 24 시간 동안 최대 10,000 개의 클라이언트 요청 가능
- [API developer](https://developers.google.com/safe-browsing/v4/)

### 목표
- 우리 프로젝트에서는 trace후 최종 목적지의 ip가 Black Seed IP로 등록되어 있는 경우에 현재의 url과 domain을 black으로 판단한다. 이런 제한에서 벗어나 추가적으로 blackUrl을 검출하는 방법을 추가하고자 한다.

### key발급 절차
1. google계정 등록 및 로그인
2. Google 개발자 콘솔 프로젝트 생성
3. API key 발급 신청
4. 'safe browsing API' 활성화<br/>
[-> 상세 가이드](https://developers.google.com/safe-browsing/v4/get-started)

### Safe Browsing 절차
- update
  - threatListUpdate API를 활용
  - blackUrl에 대한 정보를 정기적으로 얻어와 DB와 arcusCache 데이터를 갱신
  - 간략 시나리오
  - request
  - response
- search
  - fullHashes API를 활용
  - url이 blackUrl인지 확인
  - 간략 시나리오
  - request
  - response

### MySQL Table 설계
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

safe browsing : https://developers.google.com/safe-browsing/v4/update-api <br/>
safe browsing groups : https://groups.google.com/forum/#!forum/google-safe-browsing-api <br/>
safe browsing github : https://github.com/google/safebrowsing/blob/master/urls.go <br/>