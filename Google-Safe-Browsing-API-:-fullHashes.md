- 클래스 설계
  - urlHash
    - UrlHashing
  - TraceHelper에서 수행 메소드
    - traceSB
  - API통신관련
    - SafeBrowsingAPI(수정)
    - FullHashesRequest
    - FullHashesResponse
    - APIRequestUrl.h(수정)


- 수행과정
  1. threatType을 통해 Database접근 객체 생성, 업데이트 가능여부 확인 -> status값 set 1
  2. 업데이트 가능 : 3번, 불가능 : 7번
  3. updateThreatList 요청 body생성 - threatType, DB에 저장된 해시값
  4. 응답 분석, checksum확인
  5. checksum일치 : DB, cache update
  6. status값 set 0

## urlHashing
* url문법
  * scheme:[//[user:password@]host[:port]][/]path[?query][#fragment]
~~~
struct parsedURL {
    std::string scheme;
    std::string host;
    std::string path;
    std::string rawQuery;
};
~~~

* 수행과정
1. canonicalURL
   1. fragment제거(#)
   2. 공백, \t, \r, \n 제거
   3. 이스케이프 정규화
   4. Scheme 분리
   5. rawQuery 분리
   6. host 분리
   7. path 분리

2. generatePattern
   1. .

3. hashing
   1. fullHashes : sha256해싱 - base64 encoding
   2. partialHashes : sha256해싱 - prefix(4byte) 분리 - base64 encoding

## traceSB
1. 아커스 캐시와 partialHash 비교하여 중복 데이터 확인 -> expectBlackHashes 생성
2. DB에서 매칭된 type, clientState꺼내오기
3. API request생성
4. API 요청
5. response 분석
6. 응답으로 온 hash값이 fullHashes에 있으면? -> 블랙