| 메소드 | 경로                                                         | 설명                              |
| ------ | ------------------------------------------------------------ | --------------------------------- |
|  POST  | /auth/signup                                                 |      회원가입                     |
|  POST  | /auth/signin                                                 |  로그인                    |
|  GET  | /auth/finder/:email | 비밀번호 찾기 |
|  GET  | /main/list/:type | 코스 타입별 조회 |
|  GET  | /main/search/:query | 메인 검색 |
|  GET  | /main/order | 인기순 코스 조회 |
|  POST  | /review/enroll/course | 코스 리뷰 등록 |
|  POST  | /review/enroll/place | 장소 리뷰 등록 |
|  GET  | /review/list/:type | 리뷰 조회 |
|  POST  | /place/enroll | 장소 등록 - 포스트맨 등록용 |
|  POST  | /place/like | 장소 좋아요 |
|  DELETE | /place/like/:placeIdx | 장소 좋아요 취소 |
| GET | /place/info/:placeIdx | 장소 정보 조회 |
| GET | /place/search?placeName=키워드 | 장소 검색 |
| GET | /course/info/:courseIdx | 코스 정보 조회 |
| POST | /course/enroll | 코스 등록 |
| POST | /course/like | 코스 좋아요 |
| DELETE | /course/like/:courseIdx | 코스 좋아요 취소 |
| POST | /course/edit | 사용자 코스 생성 |
| GET | /course/tagSearch?tagName=키워드 | 해시태그 검색 |
| GET | /mypage/seoul | 서울시 소식 조회 |
| POST | /mypage/seoul | 서울시 소식 등록 - 포스트맨 등록용 |
| GET | /mypage/editCourse | 내가 만든 코스 조회 |
| GET | /mypage/likeCourse | 내가 찜한 코스 조회 |
| GET | /mypage/myReview | 내가 남긴 리뷰 조회 |
| GET | /mypage/likePlace | 픽플레이스 조회 |
| GET | /set/info | 회원정보 조회 |
| PUT | /set/modify/password | 비밀번호 수정 |
| PUT | /set/modify/nickname | 닉네임 수정 |
| POST | /set/contact | 이메일 문의 |
