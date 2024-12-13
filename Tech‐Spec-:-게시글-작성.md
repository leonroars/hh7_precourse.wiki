# 요약
Client 는 다음의 정보를 Request Body에 담아 Server로 전송합니다.
> - 작성자 ID(DB PK)
> - 제목
> - 내용
> - 게시글 비밀번호(6자리 int)

 Server는 이를 받아 새로운 게시글을 생성하여 영속성 계층에 저장합니다.

# 목표
훌륭한 게시글 작성 기능을 구현합니다.

# 계획
<image src = "https://raw.githubusercontent.com/leonroars/photo_distributor/main/hh7/prestudy/hh7_prestudy_member-post_erd.png" width = "1000">

위의 도식에서 알 수 있듯 `Member` 와 게시글 엔티티인 `Post`는 ***1:N*** 관계를 가집니다.


