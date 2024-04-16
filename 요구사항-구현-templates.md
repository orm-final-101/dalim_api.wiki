## URL TEMPLATE

App | Method | URL | Description | Request | Response | 상태 | 권한
-- | -- | -- | -- | -- | -- | -- | --
accounts, boards, crews, promotions, races | GET, POST, PUT, PATCH, DELETE| /app/url | 설명 | JSON Request  | JSON Response | 시작 전, 진행중, 완료 | 전체, 로그인, 작성자 
accounts | PATCH | /accounts/mypage/info/<int:user_id> | 회원정보 수정 | {profile_image: (binary),nickname: "수정 닉네임",phone_number: "010-1234-1234"} | {"id": 1,"username": "string","nickname": "수정 닉네임","phone_number": "010-1234-1234","location_city": "gyeonggi","location_district": "수정 테스트","distance": 2302,"level": {    "title": "초보",    "number": 1,    "next_distance": 500  },"profile_image": "/media/accounts/profile/2024/04/15/unnamed.jpg"}code:200 | 완료 | 로그인

## 요구사항 템플릿

1. 페이지 간략 설명
    - url : `/register`
    - 페이지 상세 설명 1
        - 페이지 상세 설명 1-1
    - 입력받는 값은 id, password입니다.

---

### 예시

1. **회원가입 기능 구현**
    
    
    - url : `/register`
    - 회원가입을 할 수 있는 페이지가 있어야합니다.
    - 입력받는 값은 id, password입니다.
        - 중복된 id로 입력할 경우 오류 발생
2. **로그인 기능 구현**
    - url : `/login`
    - 로그인을 할 수 있는 페이지가 있어야합니다.
    - 입력받는 값은 id, password입니다.
    - /account/login
    - 회원가입/로그인 버튼이 있습니다.
    - 로그인 버튼을 클릭하면 로그인 페이지로 이동합니다.