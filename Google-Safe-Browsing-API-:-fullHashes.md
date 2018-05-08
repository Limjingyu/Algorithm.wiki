- 클래스 설계
  - urlHash
    - UrlHashing : 정규화 / 접미사,접두사 분리해서 pattern생성 / hashing-> full,partial hash정보 보관 
  - TraceHelper에서 수행할 메소드
    - traceSB : 전체과정 수행 
  - API통신관련
    - SafeBrowsingAPI(수정) : url+key정보를 통해 API요청 
    - FullHashesRequest : req필요 변수 선언 / json형식 body생성
    - FullHashesResponse : res필요 변수 선언 / json형식 body분석 / checksum 일치 확인
    - APIRequestUrl.h(수정) : API URL정보 보관


- 수행과정
  1. 아커스 캐시와 partialHash 비교하여 중복 데이터 확인 -> expectBlackHashes 생성
  2. DB에서 매칭된 type, clientState꺼내오기
  3. API request생성
  4. API 요청
  5. response 분석
  6. 응답으로 온 hash값이 fullHashes에 있으면? -> 블랙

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