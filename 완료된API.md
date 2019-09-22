| 메소드 | 경로                                                         | 설명                              |
| ------ | ------------------------------------------------------------ | --------------------------------- |
|  POST  | /auth/signup                                                 |      회원가입                     |
|  POST  | /auth/signin                                                 |  로그인                    |
|  POST  | /place/enroll | 장소 등록 |
|  POST  | /place/like | 장소 좋아요 |
|  DELETE | /place/like/:placeIdx | 장소 좋아요 취소 |
| GET | /place/info/:placeIdx | 장소 정보 조회 |
| GET | /place/search?placeName=키워드 | 장소 검색 |
| GET | /course/tagSearch?tagName=키워드 | 해시태그 검색 |