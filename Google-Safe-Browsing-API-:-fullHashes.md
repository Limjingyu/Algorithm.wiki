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
  1. url 정규화, pattern생성, hashing
  2. Arcus Cache와 해시된 url 정보를 비교하여 중복 데이터 확인 -> expectBlackHashes 생성
  3. 중복된 해시정보가 있을 경우, DB에서 매칭된 type, clientState꺼내와 API request생성
  4. API 요청
  5. response 분석(responseBody의 hash정보와 'a'에서 생성한 ulrHashing정보 비교)
  6. 일치할 경우 BlackUrl로 판단