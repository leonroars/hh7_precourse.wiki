# 요약
회원 가입 기능입니다.

# 목표
사용자 경험 관점에서 부드러운 회원 가입 기능을 제공함으로써 회원 유치 효과를 극대화하고, 확보한 회원을 통해 지구를 정복하는 것입니다.

# 계획
과제의 요구사항은 클라이언트로부터 ID/PW 를 받아 해당 회원을 생성하고 영속성 저장소에 저장하는 것입니다. \
따라서 소셜 로그인 구현은 하지 않습니다. \
다만, 가상의 시나리오이지만 추후 소셜 로그인이 도입될 가능성이 높다고 가정하고 이를 고려하여 확장 가능한 `Member` Entity 설계를 목표로 합니다.

### 1. Member 엔티티 설계
| Field Name  | Type  | Null Allowance | PK |
|:-:|:-:|:-:|:-:|
| `id`  | `Long`  | Not Allowed  | PK  |
|  `stringId` |  `String` | Not Allowed  | Indexed Field  |
|  `name` | `String`  | Not Allowed  |   |
|  `encryptedPw` | `String`  | Not Allowed  |   |
|  `email` | String  | Allowed  |   |

`stringId` 필드의 경우 DB Index를 생성하여 이후 로그인 과정 및 다른 사용자의 가입 과정에서 ID로 `Member` 엔티티 특정이 효율적으로 이루어지도록 합니다.
DB Index 를 생성할 경우 `stringId` 특정의 시간 복잡도는 `O(log N)` 내에 가능하게 됩니다. (회원 수 100만일 경우 20회의 탐색)


### 2. 가입 프로세스
조사 결과 이처럼 ID/PW 를 직접 사용자로부터 받아 회원가입을 진행하는 경우, \
PW 를 일차적으로 SHA 알고리즘과 같은 암호화 방식을 통해 암호화하여 DB에 저장하는 경우가 일반적이었다고 합니다.

따라서 Spring Security의 `PasswordEncoder` 클래스를 활용하여 가입할 사용자의 계정 암호가 평문이 아닌 암호화된 문자열 형태로 저장되도록 합니다.



