## Google Safe Browsing API : updateThreatList

### 개요
- blackUrl에 대한 정보를 정기적으로 얻어와 Database와 Arcus Cache 데이터를 갱신
- API URL : `https://safebrowsing.googleapis.com/v4/threatListUpdates:fetch?key=API_KEY`

### HTTP Request/Response body
- Request body

Fields               | Description
-------              | --------
client               | 클라이언트 메타 데이터 [clientId, clientVersion]
listUpdateRequests[] | 위협 요소 목록 요청 [threatType, platformType, threatEntryType, state, constraints[maxUpdateEntries, maxDatabaseEntries, region, supportedCompressions[]]]
~~~
{
  "client": {
    "clientId":       "yourcompanyname",
    "clientVersion":  "1.5.2"
  },
  "listUpdateRequests": [{
    "threatType":      "MALWARE",
    "platformType":    "WINDOWS",
    "threatEntryType": "URL",
    "state":           "Gg4IBBADIgYQgBAiAQEoAQ==",
    "constraints": {
      "maxUpdateEntries":      2048,
      "maxDatabaseEntries":    4096,
      "region":                "US",
      "supportedCompressions": ["RAW"]
    }
  }]
}
~~~
- Request body

Fields                | Description
-------               | --------
listUpdateResponses[] | [threatType, threatEntryType, platformType, responseType, additions[], removals[], newClientState, checksum]
minimumWaitDuration   | 클라이언트가 업데이트 요청을하기 전에 대기해야하는 최소 기간
~~~
{
  "listUpdateResponses": [{
    "threatType":      "MALWARE",
    "threatEntryType": "URL",
    "platformType":    "WINDOWS",
    "responseType" :   "PARTIAL_UPDATE",
    "additions": [{
      "compressionType": "RAW",
      "rawHashes": {
        "prefixSize": 4,
        "rawHashes":  "rnGLoQ=="
      }
    }],
    "removals": [{
      "compressionType": "RAW",
      "rawIndices": {
        "indices": [0, 2, 4]
      }
    }],
    "newClientState": "ChAIBRADGAEiAzAwMSiAEDABEAFGpqhd",
    "checksum": {
      "sha256": "YSgoRtsRlgHDqDA3LAhM1gegEpEzs1TjzU33vqsR8iM="
    }
  }],
  "minimumWaitDuration": "593.440s"
}
~~~

### API 수행절차
1. threatType을 통해 Database접근 객체 생성, 업데이트 가능여부 확인 -(가능하면)-> status값 1로 변경 후 진행
2. updateThreatList 요청 body생성 - threatType, DB에 저장된 해시값 select
3. 응답 분석, checksum확인
4. checksum일치하면 DB, cache update(insert, delete)
5. status값 0으로 변경 후, 종료

### 클래스 설계
- Manager

Class                   | Description
-------                 | --------
SafeBrowsingDataManager | 스레드 / interval 60초 / 전체로직 수행 / taskFlag로 한 데몬 동시작업 방지
DataQuery.h             | query 정보
SafeBrowsingDao         | DB작업 수행

- API통신관련

Class              | Description
-------            | --------
SafeBrowsingAPI    | url+key정보를 통해 API요청 
ThreatListRequest  | req필요 변수 선언 / json형식 body생성
ThreatListResponse | res필요 변수 선언 / json형식 body분석 / checksum 일치 확인
APIRequestUrl.h    | API URL정보 보관

- Watcher

Class                        | Description
-------                      | --------
MalwareListDao.h             |
MalwareListWatcher           |
SocialEngineeringListDao.h   |
SocialEngineeringListWatcher | 

