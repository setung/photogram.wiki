### 1. 인증 &amp; 사용자 관리

기능 | HTTP 메서드 | 엔드포인트 | 설명 | 구현
-- | -- | -- | -- | --
회원가입 | POST | /users/signup | 새로운 사용자 계정 생성. | ✅
로그인 | POST | /users/login | 사용자 로그인 처리 및 JWT 발급. | ✅
비밀번호 변경 | PATCH | /users/me/password | 사용자의 비밀번호 변경. | ✅
이메일 인증 코드 발송 | POST | /users/email/send-code | 이메일로 인증 코드 전송. | ✅
프로필 정보 조회 | GET | /users/{userId} | 특정 프로필 정보 조회. | ✅
프로필 정보 조회 | GET | /users/me | 로그인한 사용자의 프로필 정보 조회. | ✅
프로필 정보 수정 | PATCH | /users/me | 사용자의 프로필 정보 수정. | ✅
프로필 사진 업로드 | POST | /users/me/profile-image | 사용자 프로필 사진 업로드. | ✅
프로필 사진 삭제 | DELETE | /users/me/profile-image | 사용자 프로필 사진 업로드. | ✅
계정 삭제 | DELETE | /users/{userId} | 계정 삭제 | ✅

### 2. 팔로우/팔로워 관리

기능 | HTTP 메서드 | 엔드포인트 | 설명 | 구현
-- | -- | -- | -- | --
팔로잉 요청 | POST | /users/{userId}/follow | 특정 유저를 팔로우 요청. | ✅
팔로잉 취소 | DELETE | /follows/{followsID} | 팔로우 취소. | ✅
팔로워 목록 조회 | GET | /users/{userId}/followers | 특정 유저의 팔로워 목록 조회.
팔로잉 목록 조회 | GET | /users/{userId}/followings | 특정 유저의 팔로잉 목록 조회.
팔로우 요청 승인 | POST | /follows/{follwId}/accept | 특정 팔로우 요청 승인. | ✅
팔로우 요청 거부 | POST | /follows/{follwId}/reject | 특정 팔로우 요청 거부. | ✅

### 3. 게시물 관리

기능 | HTTP 메서드 | 엔드포인트 | 설명 | 구현
-- | -- | -- | -- | --
게시물 업로드 | POST | /posts | 새 게시물 업로드.
게시물 수정 | PATCH | /posts/{postId} | 게시물 수정.
게시물 삭제 | DELETE | /posts/{postId} | 게시물 삭제.
게시물 상세 조회 | GET | /posts/{postId} | 특정 게시물의 상세 정보 조회.
유저 게시물 리스트 조회 | GET | /users/{userId}/posts | 특정 유저의 게시물 목록 조회.
피드 가져오기 | GET | /feed | 팔로우한 유저들의 최신 게시물 가져오기.

### 4. 댓글 관리

기능 | HTTP 메서드 | 엔드포인트 | 설명 | 구현
-- | -- | -- | -- | --
댓글 작성 | POST | /posts/{postId}/comments | 특정 게시물에 댓글 작성.
댓글 수정 | PATCH | /posts/{postId}/comments/{commentId} | 댓글 수정.
댓글 삭제 | DELETE | /posts/{postId}/comments/{commentId} | 댓글 삭제.
댓글 목록 조회 | GET | /posts/{postId}/comments | 특정 게시물의 댓글 목록 조회.

### 5. 좋아요 관리

기능 | HTTP 메서드 | 엔드포인트 | 설명 | 구현
-- | -- | -- | -- | --
게시물 좋아요 | POST | /posts/{postId}/like | 특정 게시물에 좋아요 추가.
게시물 좋아요 취소 | POST | /posts/{postId}/unlike | 특정 게시물의 좋아요 취소.
게시물 좋아요 유저 목록 조회 | GET | /posts/{postId}/likes | 특정 댓글의 좋아요 유저 목록
댓글 좋아요 | POST | /comments/{commentId}/like | 특정 댓글에 좋아요 추가.
댓글 좋아요 취소 | POST | /comments/{commentId}/unlike | 특정 댓글의 좋아요 취소.
댓글 좋아요 유저 목록 조회 | GET | /comments/{commentId}/likes | 특정 댓글의 좋아요 유저 목록

### 6. DM(Direct Message)

기능 | HTTP 메서드 | 엔드포인트 | 설명 | 구현
-- | -- | -- | -- | --
대화방 목록 조회 | GET | /conversations | 사용자의 대화방 목록 조회.
특정 대화방 메시지 조회 | GET | /conversations/{conversationId} | 특정 대화방의 메시지 목록 조회.
메시지 보내기 | POST | /conversations/{conversationId}/messages | 메시지 전송.

### 7. 검색
기능 | HTTP 메서드 | 엔드포인트 | 설명 | 구현
-- | -- | -- | -- | --
키워드 검색 | GET | /search?query={keyword} | 키워드로 유저/게시물/태그 검색.

