# 요약
서비스 이용자에 대해 JWT를 활용한 인가 및 인증를 시행함으로써 비인가 사용자의 접근을 저지합니다.

# 목표
사용자 경험을 저해하지 않으면서 충분한 사용자 자격 검증을 수행하여 신뢰할 수 있는 수준의 보안을 갖추는 것입니다.

# 계획
### 1. JWT Authorization Sequence Diagram
JWT를 이용한 Authentication 과정을 포함한 로그인 과정의 전반적인 흐름은 다음과 같습니다.

<image src = "https://raw.githubusercontent.com/leonroars/photo_distributor/main/hh7/prestudy/‎hhp_prestudy_jwt_modified.‎001.jpeg" width = "3000">


### 2. JWT : 토큰 생성, 발급, 관리 및 검증
JWT를 활용한 인가는 두 가지 JWT(`AT`와 `RT`)를 통해 이루어집니다.

Access Token을 의미하는 `AT`는 짧은 유효기간(900000ms, 15분)을 가지며 요청 헤더에 삽입됩니다. \
Refresh Token을 의미하는 `RT`는 보다 긴 유효기간(7776000000ms, 90일)을 가지며 Access Token 만료 시 재발급에 활용됩니다.

토큰 탈취를 통해 이루어질 수 있는 *XSS(Cross-site Scripting)*, *CSRF(Cross-site Request Forgery)* 공격으로부터 \
서비스를 보호하기 위한 최소한의 방비책으로 RTR(Refresh Token Rotation) 방식을 차용합니다.

*RTR*은 사용자에 대한 인가이자 전송과정에서 노출될 수 있는 JWT의 수명주기를 최대한 짧게 유지함으로써, \
제 3자의 공격이 성립할 수 있는 시간선 자체를 단축하는 방식으로 위와 같은 공격에 대응합니다. \

또한 `AT`가 만료되어 `RT` 검증을 통해 재발급 가능 여부를 검증할 때, Client가 `RT`를 `HttpOnly Cookie`로 전송하도록 합니다. \
이를 통해 해당 토큰이 HTTP 통신에 참여하는 주체만 볼 수 있고 Javascript 에게 노출되는 것을 방지합니다. \
이러한 방안을 HTTPS 통신 프로토콜과 함께 활용함으로써 Refresh Token 탈취 가능성 그 자체를 낮춥니다.

> ***CSRF(Cross-site Request Forgery)***
> - 사용자의 인증 정보(JWT)를 탈취해 해당 사용자를 가장하여 서버에 악의적 요청을 보내는 행위

> ***XSS(Cross-site Scripting)***
> - 웹 서비스에 악의적 혹은 비정상적 동작을 수행토록 하는 스크립트를 삽입하여 위해를 가하는 공격 방식.

#### 2.1 토큰 생성
JWT 생성은 `JJWT` 라이브러리를 활용해 시행합니다.

생성된 JWT는 다음의 클레임을 포함합니다.
 - *sub* : 토큰의 고유 식별 번호(UUID).
> - 이후 Redis에 보관 시 search key로 활용됩니다.
 - *issue* : 발급자.
 - *iat(issued-at)* : 토큰의 생성 시간 필드.
> - `java.util.Date` 포맷으로 표현합니다.
 - *exp(expired-at)* : 토큰의 만료 시간 필드.
> - 토큰 생성 시점 시각으로부터 미리 설정한 유효기간을 더해 계산하여 결정합니다.
 - *type* : 해당 토큰의 타입 명시. 타입은 `access` 와 `refresh` 두 가지가 존재하도록 합니다.

이렇게 생성된 JWT 토큰은 *대칭키 암호화 방식(Symmetric Encryption)* 으로 암호화됩니다. \
대칭 키는 최초에 무작위로 생성된 base64 인코딩 방식의 문자열로, 별도의 저장소에 비공개 상태로 저장되어 안전한 암호화를 보장합니다.

#### 2.2 토큰 발급
토큰 발급 대상은 다음의 두 가지 조건 중 하나를 만족하는 사용자입니다.
- 조건 1. 방금 로그인 성공한 사용자
- 조건 2. 기존에 로그인 한 상태였으나 두 토큰이 모두 만료되어 재로그인한 사용자.

토큰은 Request Body에 담아 발급합니다.

#### 2.3 토큰 관리 및 검증
서비스 이용 중 `AT`가 만료되어 재발급이 필요한 경우, 클라이언트는 서버 측의 재발급 Endpoint로 요청을 보냅니다. \
이때 클라이언트는 `HttpOnly` 쿠키에 만료된 `AT`와 짝을 이루는 `RT`를 담아 전송합니다. \

서버는 수령한 `RT`에 대해 다음의 두 가지 검증 작업을 수행합니다.
1. Redis 의 Not-Allowed Token List 에 해당 `RT` 존재 여부 확인.
 - 존재하는 경우 : 이미 사용자가 새로운 토큰 쌍을 발급 받았으므로 해당 토큰은 유효하지 않습니다. `401 Unauthorized`를 반환합니다.
 - 존재하지 않는 경우 : 토큰 자체의 유효성을 검증합니다.
2. 토큰 자체 유효성 검증
`RT`를 파싱하여 검증 시점 기준 만료 여부를 확인합니다.
 - 만료하지 않은 경우
   - 새로운 `AT`와 `RT`를 생성하여 각각 Request Header와 `HttpOnly Cookie`에 담아 클라이언트로 반환합니다.
   - 기존의 `RT`는 Redis 의 Not-Allowed Token List 에 추가합니다. 해당 토큰은 Redis에 의해 만료 이후 삭제 됩니다.
 - 만료한 경우 : `401 Unauthorized` 를 반환합니다. Client는 사용자가 다시 로그인 하도록 로그인 Endpoint로 Redirect 합니다.

