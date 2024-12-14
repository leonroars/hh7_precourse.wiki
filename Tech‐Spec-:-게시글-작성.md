# 요약
Client 는 다음의 정보를 Request Body에 담아 Server로 전송합니다.
> - 작성자 ID(DB PK)
> - 제목
> - 내용
> - 게시글 비밀번호(6자리 int)

 Server는 이를 받아 새로운 게시글을 생성하여 영속성 계층에 저장합니다.

# 목표
게시글 작성 기능을 구현합니다.

# 계획
<image src = "https://raw.githubusercontent.com/leonroars/photo_distributor/main/hh7/prestudy/hh7_prestudy_member-post_erd.png" width = "1000">

### 1. 엔티티 설계
위의 도식에서 알 수 있듯 `Member` 와 게시글 엔티티인 `Post`는 ***1:N*** 관계를 가집니다.
따라서 두 엔티티 설계시 이러한 관계가 잘 반영될 수 있도록 `@OneToMany`, `@ManyToOne` 어노테이션을 활용합니다.

### 2. 게시글 작성 프로세스
게시글 작성 프로세스는 크게 다음과 같은 단계로 진행됩니다.

1. Client는 Request header에 JWT access token(이하 `AT`)을, Request body에 *요약* 에서 기술한 네 가지 값을 담아 Server로 전송합니다.
2. Server는 토큰 검증을 통해 사용자에 대한 authorization 을 실시합니다.
> - 이때 토큰 만료 및 재로그인 필요 시엔 이를 알리는 메세지와 함께 `401 Unauthorized`를 반환합니다.
3. Authorization 통과한 사용자일 경우, 수령한 Request body를 DTO에 bind 한 후 이를 비즈니스 로직으로 전달하여 새로운 게시글을 생성하고 영속성 계층에 저장합니다.
4. 성공한 경우 `201 Created` 를 반환합니다.


