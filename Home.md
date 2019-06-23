BASE URL
============
http://?????:3000
--------------

# 최신 업데이트 내역

> 2019.06.23

> 전체적인 라우팅 구조 간략 설계

----------------


# 공연 정보(Theater)

### [공연 리스트 조회](https://github.com/GoldenTicketGroup/GoldenTicketServer/wiki/%EA%B3%B5%EC%97%B0-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)

### [공연 상세 조회](https://github.com/GoldenTicketGroup/GoldenTicketServer/wiki/공연-상세-조회)
### [공연 등록](https://github.com/GoldenTicketGroup/GoldenTicketServer/wiki/공연-등록)
### [공연 삭제](https://github.com/GoldenTicketGroup/GoldenTicketServer/wiki/공연-삭제)
### [공연 수정](https://github.com/GoldenTicketGroup/GoldenTicketServer/wiki/공연-수정)

# 응모(Lottery)
### [응모 등록](https://github.com/GoldenTicketGroup/GoldenTicketServer/wiki/%EC%9D%91%EB%AA%A8-%EB%93%B1%EB%A1%9D)
### [응모 상세 조회](https://github.com/GoldenTicketGroup/GoldenTicketServer/wiki/%EC%9D%91%EB%AA%A8-%EC%83%81%EC%84%B8-%EC%A1%B0%ED%9A%8C)
### [응모 리스트 조회](https://github.com/GoldenTicketGroup/GoldenTicketServer/wiki/%EC%9D%91%EB%AA%A8-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)
# 당첨 티켓(Ticket?)

### [당첨 티켓 리스트 조회](https://github.com/GoldenTicketGroup/GoldenTicketServer/wiki/%EB%8B%B9%EC%B2%A8-%ED%8B%B0%EC%BC%93-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)

### [당첨 티켓 상세 조회](https://github.com/GoldenTicketGroup/GoldenTicketServer/wiki/%EB%8B%B9%EC%B2%A8-%ED%8B%B0%EC%BC%93-%EC%83%81%EC%84%B8-%EC%A1%B0%ED%9A%8C)
### [당첨 삭제](https://github.com/GoldenTicketGroup/GoldenTicketServer/wiki/%EB%8B%B9%EC%B2%A8-%EC%82%AD%EC%A0%9C)

# 스케쥴 정보(Schedule)
### [스케쥴 등록](https://github.com/GoldenTicketGroup/GoldenTicketServer/wiki/%EC%8A%A4%EC%BC%80%EC%A5%B4-%EB%93%B1%EB%A1%9D)
### [스케쥴 리스트 조회](https://github.com/GoldenTicketGroup/GoldenTicketServer/wiki/%EC%8A%A4%EC%BC%80%EC%A5%B4-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)
### [스케쥴 수절](https://github.com/GoldenTicketGroup/GoldenTicketServer/wiki/%EC%8A%A4%EC%BC%80%EC%A5%B4-%EC%88%98%EC%A0%95)
### [스케쥴 삭제](https://github.com/GoldenTicketGroup/GoldenTicketServer/wiki/%EC%8A%A4%EC%BC%80%EC%A5%B4-%EC%82%AD%EC%A0%9C)
# 좋아요(Like) - Theater
### [좋아요](https://github.com/GoldenTicketGroup/GoldenTicketServer/wiki/좋아요)
### [좋아요 취소](https://github.com/GoldenTicketGroup/GoldenTicketServer/wiki/좋아요-취소)
# 콘텐츠(Post)
### [콘텐츠 등록](https://github.com/GoldenTicketGroup/GoldenTicketServer/wiki/%EC%BD%98%ED%85%90%EC%B8%A0-%EB%93%B1%EB%A1%9D)
### [콘텐츠 상세 조회](https://github.com/GoldenTicketGroup/GoldenTicketServer/wiki/%EC%BD%98%ED%85%90%EC%B8%A0-%EC%83%81%EC%84%B8-%EC%A1%B0%ED%9A%8C)
### [콘텐츠 리스트 조회](https://github.com/GoldenTicketGroup/GoldenTicketServer/wiki/%EC%BD%98%ED%85%90%EC%B8%A0-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)
### [콘텐츠 수정](https://github.com/GoldenTicketGroup/GoldenTicketServer/wiki/%EC%BD%98%ED%85%90%EC%B8%A0-%EC%88%98%EC%A0%95)
### [콘틴츠 삭제](https://github.com/GoldenTicketGroup/GoldenTicketServer/wiki/%EC%BD%98%ED%85%90%EC%B8%A0-%EC%82%AD%EC%A0%9C)
# User
### [회원가입](https://github.com/GoldenTicketGroup/GoldenTicketServer/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85)
### [로그인](https://github.com/GoldenTicketGroup/GoldenTicketServer/wiki/로그인)

========================

# 지난 이슈

> 2019.05.29
> sample

-------------

> 2019.05.26
> sample

> 서버에 댓글 관련 기능, 에피소드 상세 보기 기능은 더미데이터를 아직 반환해주지 않습니다.

> 기능은 구현되어있지 않기 때문에 데이터는 매번 같은 값만 나올 것입니다.

> URL 정했던 거에서 수정 된 점 있으니 참고해주시기 바랍니다.

> 회원가입 -> [POST] ~/auth/user/signup 로 변경

> 로그인   -> [POST] ~/auth/user/signin 로 변경

>  URL 변경 -> [GET] ~/webtoon/comics/sort/:flag 로 변경

> 메인화면에서 만화 전체보기로 수정

> 만화 상세 보기   -> [GET] ~/webtoon/comics/:comicsIdx 로 변경

> 에피소드 상세 보기   -> [GET] ~/webtoon/comics/episodes/:episodeIdx 로 변경

> 댓글 전체 보기   -> [GET] ~/webtoon/comics/episodes/:episodeIdx/comments 로 변경

> 댓글 작성하기   -> [POST] ~/webtoon/comics/episodes/:episodeIdx/comments 로 변경
--------------