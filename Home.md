Welcome to the Server_Pickple wiki!

API 명세서

### BASE URL : http://13.209.233.217:3000

* [`완료된 API` - 완료된 API](완료된API)

## user
* [`/auth/signin` - 로그인](로그인)
* [`/auth/signup` - 회원가입](회원가입)
* [`/auth/duplicated/:flag/:input` - 중복확인(보류)](중복확인)
* [`/auth/finder/:email` - 비밀번호 찾기](비밀번호찾기)
   
  
## main
* [`/main/list/:type` - 코스 타입별 조회](코스타입별조회)
* [`/main/search/:query` - 메인 검색(코스필요)](메인검색)
* [`/main/order` - 인기순 코스 조회](인기순코스조회)


## review
* [`/review/enroll/course` - 코스 리뷰 등록](코스리뷰등록)
* [`/review/enroll/place` - 장소 리뷰 등록](장소리뷰등록)
* [`/review/list/:type` - 리뷰 조회](리뷰조회)


## course
* [`/course/info/:courseIdx` - 코스 정보 조회](코스정보조회)
* [`/course/like` - 코스 좋아요](코스좋아요)
* [`/course/like/:courseIdx` - 코스 좋아요 취소](코스좋아요취소)
* [`/course/edit` - 사용자 코스 생성](사용자코스생성)
* [`/course/edit` - 사용자 코스 수정](사용자코스수정)
* [`/course/edit/:courseIdx` - 사용자 코스 삭제](사용자코스삭제)
* [`/course/enroll` - 코스 등록(포스트맨용)](코스등록)
* [`/course/tagSearch?tagName={키워드}` - 해시태그 검색](해시태그검색)


## place
* [`/place/info/:placeIdx` - 장소 정보 조회](장소정보조회)
* [`/place/enroll` - 장소 등록(포스트맨용)](장소등록)
* [`/place/search?placeName={키워드}` - 장소 검색](장소검색)
* [`/place/like` - 장소 좋아요](장소좋아요)
* [`/place/like/:placeIdx` - 장소 좋아요 취소](장소좋아요취소)
 
 
## mypage
* [`/mypage/seoul` - 서울시 소식 조회](서울시소식조회)
* [`/mypage/seoul` - 서울시 소식 등록(포스트맨용)](서울시소식등록)
* [`/mypage/editCourse` - 내가 만든 코스 조회](내가만든코스조회)
* [`/mypage/likeCourse` - 내가 찜한 코스 조회](내가찜한코스조회)
* [`/mypage/myReview` - 내가 남긴 리뷰 조회](내가남긴리뷰조회)
* [`/mypage/likePlace` - 픽플레이스 조회](픽플레이스조회)


## set
* [`/set/info` - 회원정보 조회](회원정보조회)
* [`/set/modify/password` - 비밀번호 수정](비밀번호수정)
* [`/set/modify/nickname` - 닉네임 수정](닉네임수정)
* [`/set/contact` - 이메일 문의](이메일문의)