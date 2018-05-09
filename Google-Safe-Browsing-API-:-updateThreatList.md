## Google Safe Browsing API : updateThreatList

### 개요
- blackUrl에 대한 정보를 정기적으로 얻어와 Database와 Arcus Cache 데이터를 갱신
- API URL : `https://safebrowsing.googleapis.com/v4/threatListUpdates:fetch?key=API_KEY`
- BlackUrl HashData Count
  - MALWARE : 36만개 내외
  - SOCIAL ENGINEERING : 113만개 내외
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
1. 데몬의 taskFlag값이 true일 경우, taskFlag = false로 변경 후 아래 작업을 수행 <br/>
   　　　　　　　　　false일 경우, 현재 task는 SLEEP으로 전환
~~~
this->running = RUNNING;

if (taskFlag)
{
   taskFlag = false;
   updateSafeBrowsingList(pConn.get());
   taskFlag = true;
}
~~~
2. threatType을 기준으로 SafeBrowsingDao 객체 생성 및 UPDATE query실행 <br/>
   `UPDATE sb_master SET status = 1 WHERE threat_type = ? AND fetch_available_time <= NOW() AND status = 0;` <br/>
   　UPDATE query가 성공하면 update작업을 진행 <br/>
   　　　　　　　　　실패하면 continue
3. updateThreatList 요청 body생성 : threatType, state값을 set <br/>
   　full update의 경우, state값은 공백문자열`""`로 지정 <br/>
   　partial update의 경우, state값과 rawhash값을 Database에서 SELECT
4. SafeBrowsingAPI 객체를 생성하여 `threatListUpdate:fetch` POST요청
5. 응답 분석, checksum확인
6. checksum일치하면 DB, cache update(insert, delete)
7. status값 0으로 변경 후, 종료

### 클래스 설계
- Data Manager

Class                   | Description
-------                 | -------- 
SafeBrowsingDataManager | 스레드로 60초의 interval로 수행<br/> taskFlag로 한 데몬 동시작업 방지
DataQuery.h             | query 정보
SafeBrowsingDao         | DataBase Access 작업 수행

- API통신관련

Class              | Description
-------            | --------
SafeBrowsingAPI    | url+key정보를 통해 API요청 
ThreatListRequest  | 멤버변수 : threatType, state<br/> json형식의 요청 body생성
ThreatListResponse | 멤버변수 : threatType, responseType, newClientState, checksum, minimumWaitDuration, addBuffer, removeBuffer <br/> 응답body분석 <br/> checksum 일치 확인
APIRequestUrl.h    | API요청 URL 정보

- Watcher

Class                        | 
-------                      | 
MalwareListDao.h             | 
MalwareListWatcher           |
SocialEngineeringListDao.h   |
SocialEngineeringListWatcher | 

