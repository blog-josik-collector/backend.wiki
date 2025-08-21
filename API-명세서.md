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
    Authorization|string|Bearer {jwt}

## 공통 예외 처리

| Status Code               | 설명                                       | 응답 예시 (JSON) |
|---------------------------|--------------------------------------------|------------------|
| 400 Bad Request           | 잘못된 요청, 필수 파라미터 누락, 형식 오류 |                  |
| 401 Unauthorized          | 인증 실패 (토큰 누락, 만료)                |                  |
| 403 Forbidden             | 권한 부족 (권한 없는 사용자 접근)          |                  |
| 404 Not Found             | 존재하지 않는 리소스 요청                  |                  |
| 500 Internal Server Error | 서버 내부 오류                             |                  |

### 400 Bad Request

클라이언트 요청이 유효하지 않습니다(필수 필드 누락, 형식 오류 등).

예시 응답(수정예정)

```json
{
  "status": 400,
  "error": "Bad Request",
  "message": "Invalid request parameter."
}
```

대표 원인

- 잘못된 쿼리/바디/헤더 값
- 허용되지 않은 값 범위

### 401 Unauthorized 

인증이 필요하거나, 제공된 자격 증명이 유효하지 않습니다.

예시 응답(수정예정)

```json
{
  "status": 401,
  "error": "Unauthorized",
  "message": "Authentication required."
}
```

대표 원인

- `Authorization` 헤더 누락
- 만료/무효 토큰

### 403 Forbidden 

인증은 되었으나 해당 리소스에 대한 권한이 없습니다.

예시 응답(수정예정)

```json
{
  "status": 403,
  "error": "Forbidden",
  "message": "You do not have permission to access this resource."
}
```

대표 원인

- 역할/권한 부족
- 접근 정책 위반

### 404 Not Found   

요청한 리소스를 찾을 수 없습니다.

예시 응답(수정예정)

```json
{
  "status": 404,
  "error": "Not Found",
  "message": "Resource not found."
}
```

대표 원인

- 존재하지 않는 리소스 ID
- 삭제된 리소스

### 500 Internal Server Error

서버 내부 오류가 발생했습니다.

예시 응답(수정예정)

```json
{
  "status": 500,
  "error": "Internal Server Error",
  "message": "An unexpected error occurred. Please try again later."
}
```

권장 조치

- 동일 요청을 일정 시간 후 재시도
- 지속 발생 시 지원 채널로 문의