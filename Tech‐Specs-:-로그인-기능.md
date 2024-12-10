# 요약
클라이언트로부터 ID와 PW를 JSON 포맷의 요청으로 전달 받아 로그인 비즈니스 로직을 실행합니다. \
이때 ID와 PW는 각각 다음의 규칙을 따릅니다.
- ID : 4~10자 / 알파벳 소문자 + 숫자
- PW : 8~15자 / 알파벳 대소문자 + 숫자

로그인 성공 시 JWT 토큰을 발급합니다. \
로그인 실패 시 이를 알리는 적절한 메세지와 HTTP Status Code를 클라이언트에 반환합니다.

# 목표
- 민감한 정보를 *MITM* 과 같은 외부의 공격 시도로부터 안전하게 보호할 수 있는 로그인 기능을 구현한다.

# 계획

### 1. 로그인 로직
로그인은 클라이언트로부터 받은 Request Body에 담긴 ID와 PW를 검증하는 것으로부터 시작됩니다. \
이때 최소한의 보안 보장을 위해 - eavesdropping 혹은 MITM이 용이하지 않도록 함으로써 - 클라이언트와 서버의 통신은 HTTPS 프로토콜 기반으로 이루어지도록 합니다.

Request로부터 전달받은 ID 및 PW에 대한 검증은 다음과 같은 절차로 진행됩니다.
1. DB 내 해당 ID 가진 회원 존재 여부 확인 : 탐색 효율을 위해 `Member` 테이블 의 `string_id` 컬럼에 대해 인덱스를 생성합니다.
2. 존재할 경우 단일 조회 쿼리를 이용하여 해당 회원의 PW와 전달받은 PW를 비교 검증합니다.


두 가지 검증 절차 모두 만족할 경우 JWT 토큰과 함께 `HTTP 200 OK`를 반환합니다. \
둘 중 하나라도 만족하지 않을 경우 `HTTP 401 Unauthorized` 를 반환합니다.


### 2. JWT : 토큰 발급, 관리와 검증 로직

#### 2.1 토큰 발급
JWT 토큰 생성은 JJWT 라이브러리를 이용해 시행합니다. \
이때 생성된 토큰은 다음의 정보를 포함합니다.
 - *sub* : 토큰의 고유 식별 번호(UUID). 이후 Redis에 보관 시 search key로 활용됩니다.
 - *issue* : 발급자.
 - *iat(issued-at)* : 토큰의 생성 시간 필드입니다.
 - *exp(expired-at)* : 토큰의 만료 시간 필드입니다. 토큰 검증 로직 내에서 수령한 토큰 복호화 후 이 필드를 확인하여 만료 시 `HTTP 401 Unauthorized`를 반환하고 Redis의 not-allowed 토큰 리스트에 저장합니다.

이렇게 생성된 JWT 토큰은 *대칭키 암호화 방식(Symmetric Encryption)* 으로 암호화됩니다. \
대칭 키는 별도의 저장소에 비공개 상태로 저장되어 안전한 암호화를 보장합니다.

#### 2.2 토큰 관리 : `Refresh Token` & `Access Token` 


<image src = "https://raw.githubusercontent.com/leonroars/photo_distributor/main/hh7/prestudy/‎hhp_prestudy_jwtauth_normal.‎001.jpeg" width = "2000px">


