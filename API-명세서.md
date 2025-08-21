# 목차

1. [API 공통사항](#api-공통사항)
    - [Request header 형식](#request-header-형식)
    - [공통 예외 처리](#공통-예외-처리)

| 대분류                  | 소분류        | 기능                              | method | URI                                              | API 호출 가능 권한 |
|-------------------------|---------------|-----------------------------------|--------|--------------------------------------------------|--------------------|
| 인증                    |               | 로그인                            | POST   | /api/v1/auth/login                               | USER               |
|                         |               | 로그아웃                          | POST   | /api/v1/auth/logout                              | USER               |
| 회원정보                |               | 회원가입                          | POST   | /api/v1/users                                    | USER               |
|                         |               | 회원정보 조회                     | GET    | /api/v1/users/me                                 | USER               |
|                         |               | 회원정보 수정                     | PUT    | /api/v1/users/me                                 | USER               |
|                         |               | 회원정보 통합                     | POST   | /api/v1/users/me/merge                           | USER               |
|                         |               | 회원탈퇴                          | DELETE | /api/v1/users/me                                 | USER               |
|                         |               | 닉네임 중복여부                   | GET    | /api/v1/users/check-nickname?nickname={nickname} | USER               |
| 기술 블로그 포스팅 정보 | 조회 기능     | 포스팅 목록 조회                  | GET    | /api/v1/posts                                    | USER               |
|                         |               | 포스팅 한 건 조회                 | GET    | /api/v1/posts/{postId}                           | USER               |
|                         | 좋아요 기능   | 좋아요 등록                       | POST   | /api/v1/posts/{postId}/likes                     | USER               |
|                         |               | 좋아요 취소                       | DELETE | /api/v1/posts/{postId}/likes                     | USER               |
|                         |               | 내가 좋아요 누른 포스팅 목록 조회 | GET    | /api/v1/posts/likes/me                           | USER               |
|                         | 즐겨찾기 기능 | 즐겨찾기 등록                     | POST   | /api/v1/posts/{postId}/bookmarks                 | USER               |
|                         |               | 즐겨찾기 삭제                     | DELETE | /api/v1/posts/{postId}/bookmarks                 | USER               |
|                         |               | 내 즐겨찾기 목록 조회             | GET    | /api/v1/posts/bookmarks/me                       | USER               |
|                         | 수정 기능     | 포스팅 수정                       | PUT    | /api/v1/admin/posts/{postId}                     | ADMIN              |
|                         | 댓글 기능     | 댓글 작성                         | POST   | /api/v1/posts/{postId}/comments                  | USER               |
|                         |               | 댓글 목록 조회                    | GET    | /api/v1/posts/{postId}/comments                  | USER               |
|                         |               | 댓글 수정                         | PUT    | /api/v1/comments/{commentId}                     | USER               |
|                         |               | 댓글 삭제                         | DELETE | /api/v1/comments/{commentId}                     | USER               |
|                         |               | 대댓글 작성                       | POST   | /api/v1/comments/{commentId}/replies             | USER               |
|                         |               | 대댓글 조회                       | GET    | /api/v1/comments/{commentId}/replies             | USER               |
|                         |               | 대댓글 수정                       | PUT    | /api/v1/replies/{replyId}                        | USER               |
|                         |               | 대댓글 삭제                       | DELETE | /api/v1/replies/{replyId}                        | USER               |
|                         |               | 내가 작성한 댓글/대댓글 조회      | GET    | /api/v1/comments/me                              | USER               |
|                         | 신고 기능     | 게시글이 이상해요 등록            | POST   | /api/v1/posts/{postId}/reports                   | USER               |
|                         |               | 게시글이 이상해요 상태 목록 조회  | GET    | /api/v1/admin/posts/reports                      | ADMIN              |
|                         |               | 게시글이 이상해요 상태 변경       | PUT    | /api/v1/admin/posts/{postId}/reports             | ADMIN              |
|                         |               | 댓글 신고 등록                    | POST   | /api/v1/comments/{commentId}/reports             | USER               |
|                         |               | 댓글 신고 상태 목록 조회          | GET    | /api/v1/admin/comments/reports                   | ADMIN              |
|                         |               | 댓글 신고 상태 변경               | PUT    | /api/v1/admin/comments/{commentId}/reports       | ADMIN              |

# API 공통사항

- request 시 application/json 사용 
- response 시 마찬가지로 content-type 을 application/json 으로 응답함

## Request header 형식
- 회원 인증이 필요한 API의 경우 추가해야함(비회원 제외)
    key|type|value
    ---|---|---
    api_key|string|Bearer {jwt}

## 공통 예외 처리

| Status Code               | 설명                                       | 응답 예시 (JSON) |
|---------------------------|--------------------------------------------|------------------|
| 400 Bad Request           | 잘못된 요청, 필수 파라미터 누락, 형식 오류 |                  |
| 401 Unauthorized          | 인증 실패 (토큰 누락, 만료)                |                  |
| 403 Forbidden             | 권한 부족 (권한 없는 사용자 접근)          |                  |
| 404 Not Found             | 존재하지 않는 리소스 요청                  |                  |
| 500 Internal Server Error | 서버 내부 오류                             |                  |

### 400 Bad Request
### 400 Bad Request
### 400 Bad Request
### 400 Bad Request
### 400 Bad Request
### 400 Bad Request
### 400 Bad Request