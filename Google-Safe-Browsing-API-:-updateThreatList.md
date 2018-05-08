- 클래스 설계
  - Manager Thread
    - SafeBrowsingDataManager : 스레드 / interval 60초 / 전체로직 수행 / taskFlag로 한 데몬 동시작업 방지
    - DataQuery.h : query 정보
    - SafeBrowsingDao : DB작업 수행
  - API통신관련
    - SafeBrowsingAPI : url+key정보를 통해 API요청 
    - ThreatListRequest : req필요 변수 선언 / json형식 body생성
    - ThreatListResponse : res필요 변수 선언 / json형식 body분석 / checksum 일치 확인
    - APIRequestUrl.h : API URL정보 보관
  - Watcher
    - MalwareListDao.h
    - MalwareListWatcher
    - SocialEngineeringListDao.h
    - SocialEngineeringListWatcher

- 수행과정
  1. threatType을 통해 Database접근 객체 생성, 업데이트 가능여부 확인 -(가능하면)-> status값 1로 변경 후 진행
  2. updateThreatList 요청 body생성 - threatType, DB에 저장된 해시값 select
  3. 응답 분석, checksum확인
  4. checksum일치하면 DB, cache update(insert, delete)
  5. status값 0으로 변경 후, 종료