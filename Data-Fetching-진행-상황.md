## 공통 및 기타
- ~~`[GET] /professors` : 교수 소개~~  
- ~~`[GET] /members/{degree}` : 구성원 및 졸업생 소개~~
- `[GET] /publications/{type}` : 학술지, 학술대회, 특허, 도서 소개
- `[GET] /en/projects` : 현재 진행 프로젝트  
- ~~`[GET] /projects` : 현재 진행 프로젝트~~
- ~~`[GET] /researchArea` : 연구분야 조회~~
- ~~`[GET] /researchEquipment` : 연구장비 조회~~

<br>

## 게시판
- `[GET] /board/notice/{id}` : 소식 조회
- `[GET] /board/activity/{id}`: 활동 내역 조회
- `[GET] /board/{boardType}/page/{page}` : 게시글 페이지별 조회

<br>

## 관리자 메뉴
- `[POST] /admin/sign-up` : 관리자 회원가입
- `[POST] /login` : 관리자 로그인
- `[POST] /admin/board` : 게시글 등록
- `[PUT] /admin/board/{boardType}/{id}` : 게시글 수정
- `[DELETE] /admin/board/{boardType}/{id}` : 게시글 삭제
- `[POST] /admin/members` : 구성원 등록
- `[PUT] /admin/members/{id}` : 구성원 수정
- `[DELETE] /admin/members/{id}` : 구성원 삭제
- `[POST] /admin/projects` : 현재 진행 프로젝트 등록
- `[PUT] /admin/projects/{id}` : 현재 진행 프로젝트 수정
- `[DELETE] /admin/projects/{id}` : 현재 진행 프로젝트 삭제
- `[POST] /admin/publications` : 학술지, 학술대회, 특허, 도서 소개 등록
- `[PUT] /admin/publications/{id}` : 학술지, 학술대회, 특허, 도서 소개 수정
- `[DELETE] /admin/publications/{id}` : 학술지, 학술대회, 특허, 도서 소개 삭제
- `[POST] /admin/professors` : 교수 소개 등록
- `[PUT] /admin/professors/{id}` : 교수 소개 수정
- `[DELETE] /admin/professors/{id}` : 교수 삭제
- `[POST] /admin/researchArea` : 연구분야 등록
- `[PUT] /admin/researchArea/{id}` : 연구분야 수정
- `[DELETE] /admin/researchArea/{id}` : 연구분야 삭제
- `[POST] /admin/researchEquipment` : 연구장비 등록
- `[PUT] /admin/researchEquipment/{id}` : 연구장비 수정
- `[DELETE] /admin/researchEquipment/{id}` : 연구장비 삭제
