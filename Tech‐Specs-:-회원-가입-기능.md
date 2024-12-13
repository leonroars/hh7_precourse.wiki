# 요약
회원 가입 기능입니다.

# 목표
사용자 경험 관점에서 부드러운 회원 가입 기능을 제공함으로써 회원 유치 효과를 극대화하고, 확보한 회원을 통해 지구를 정복하는 것입니다.

# 계획
과제의 요구사항은 클라이언트로부터 ID/PW 를 받아 해당 회원을 생성하고 영속성 저장소에 저장하는 것입니다. \
따라서 소셜 로그인 구현은 하지 않습니다. \
다만, 가상의 시나리오이지만 추후 소셜 로그인이 도입될 가능성이 높다고 가정하고 이를 고려하여 확장 가능한 `Member` Entity 설계를 목표로 합니다.

### Member Entity 설명
<image src = "https://raw.githubusercontent.com/leonroars/photo_distributor/main/hh7/prestudy/hh7_prestudy_member-post_erd.png" width = "1000">


