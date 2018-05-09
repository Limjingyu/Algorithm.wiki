## Google Safe Browsing API : fullHashes

### 개요
- UrlHashing값이 Arcus Cache에 존재할 경우 blackUrl인지 확인
- API URL : `https://safebrowsing.googleapis.com/v4/fullHashes:find?key=API_KEY`

### HTTP Request/Response body
- Request body

Fields       | Description
-------      | --------
client       | 클라이언트 메타 데이터 [clientId, clientVersion]
clientStates | Database의 state값
threatInfo   | 확인하고자 하는 urlhasing정보
~~~
{
  "client": {
    "clientId":      "yourcompanyname",
    "clientVersion": "1.5.2"
  },
  "clientStates": [
    "ChAIARABGAEiAzAwMSiAEDABEAE=",
    "ChAIAhABGAEiAzAwMSiAEDABEOgH"
  ],
  "threatInfo": {
    "threatTypes":      ["MALWARE", "SOCIAL_ENGINEERING"],
    "platformTypes":    ["WINDOWS"],
    "threatEntryTypes": ["URL"],
    "threatEntries": [
      {"hash": "WwuJdQ=="},
      {"hash": "771MOg=="},
      {"hash": "5eOrwQ=="}
    ]
  }
}
~~~

- Response body

Fields                | Description
-------               | --------
matches               | 위협url에 대한 fullHash 정보
minimumWaitDuration   | 최소 대기 시간
negativeCacheDuration | -
~~~
{
  "matches": [{
    "threatType":      "MALWARE",
    "platformType":    "WINDOWS",
    "threatEntryType": "URL",
    "threat": {
      "hash": "WwuJdQx48jP-4lxr4y2Sj82AWoxUVcIRDSk1PC9Rf-4="
    },
    "threatEntryMetadata": {
      "entries": [{
        "key": "bWFsd2FyZV90aHJlYXRfdHlwZQ==",  // base64-encoded "malware_threat_type"
        "value": "TEFORElORw=="  // base64-encoded "LANDING"
       }]
    },
    "cacheDuration": "300.000s"
  }, {
    "threatType":      "SOCIAL_ENGINEERING",
    "platformType":    "WINDOWS",
    "threatEntryType": "URL",
    "threat": {
      "hash": "771MOrRPMn6xPKlCrXx_CrR-wmCk0LgFFoSgGy7zUiA="
    },
    "threatEntryMetadata": {
      "entries": []
    },
    "cacheDuration": "300.000s"
  }],
  "minimumWaitDuration": "300.000s",
  "negativeCacheDuration": "300.000s"
}
~~~

### API 수행절차
1. url 정규화, pattern생성, hashing
2. Arcus Cache와 해시된 url 정보를 비교하여 중복 데이터 확인
3. 중복된 해시정보가 있을 경우, Database에서 매칭되는 type, clientState꺼내와 API request생성
4. API 요청
5. response 분석(responseBody의 hash정보와 'a'에서 생성한 ulrHashing정보 비교)
6. 일치할 경우 BlackUrl로 판단

## 클래스 설계
- urlHash

Class      | Description
-------    | --------
UrlHashing | url정규화 <br/> 접미사,접두사 분리 후 pattern생성 <br/> SHA256해싱으로 full,partial hash정보 추출

- TraceHelper에서 수행할 메소드

Method    | Description
-------   | --------
traceSB() | 전체과정 수행

- API통신관련

Class              | Description
-------            | --------
SafeBrowsingAPI    | url+key정보를 통해 API요청 
FullHashesRequest  | json형식의 요청 body생성 <br/> 멤버변수 : threatType <br/> 　　　　　vector<string> clientState <br/> 　　　　　vector<string> threatEntries
FullHashesResponse | 응답 body분석 <br/> 멤버변수 : malHashes <br/> 　　　　　 socialHashes <br/> 　　　　　 minimumWaitDuration <br/> 　　　　　 negativeCacheDuration
APIRequestUrl.h    | API URL정보 보관