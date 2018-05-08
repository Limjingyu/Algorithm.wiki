- 클래스 설계
  - urlHash
    - UrlHashing
  - TraceHelper쪽
    - traceSB
  - API통신관련
    - SafeBrowsingAPI
    - FullHashesRequest
    - FullHashesResponse
    - APIRequestUrl.h


- 수행과정
  1. threatType을 통해 Database접근 객체 생성, 업데이트 가능여부 확인 -> status값 set 1
  2. 업데이트 가능 : 3번, 불가능 : 7번
  3. updateThreatList 요청 body생성 - threatType, DB에 저장된 해시값
  4. 응답 분석, checksum확인
  5. checksum일치 : DB, cache update
  6. status값 set 0