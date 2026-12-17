# Share Diary | JSP 일기 서비스

2021.07 ~ 2021.08 / 팀 프로젝트 / 메인 화면과 공통 메뉴 담당

개인 일기, 공개 일기, 두 사람이 주고받는 교환 일기를 한 사이트에서 쓸 수 있습니다. 저는 메인 화면에서 최근 글을 읽고 각 일기장과 게시판으로 이동하는 부분을 구현했습니다.

![메인 화면과 일기장](docs/share-diary/06_screens_collage.png)

## 메인 화면에서 최근 글을 보여 주는 방법

공개 일기와 게시판 글은 상세 화면에서 사용하는 주소와 목록에 표시할 정보가 다릅니다. 메인 화면에서는 두 목록을 따로 렌더링했습니다.

| 영역 | 화면에 표시하는 정보 | 관련 코드 |
| --- | --- | --- |
| 공개 일기 | 제목, 작성일, 기분과 상세 페이지 링크 | [index.jsp](shareDiary/src/main/webapp/index.jsp) |
| 게시판 | 최근 글 목록과 썸네일. 사진이 없는 글은 기본 이미지 표시 | [index.css](shareDiary/src/main/webapp/css/index.css) |
| 공통 메뉴 | 일기장과 게시판으로 이동하는 배너와 내비게이션 | [menu.css](shareDiary/src/main/webapp/css/menu.css) |

[메인 서블릿](shareDiary/src/main/java/shareDiary/web/Index.java)은 두 목록을 `openDiaryList`와 `boardList`로 나눠 JSP에 넘깁니다. JSP에서는 각 목록을 JSTL의 `c:forEach`로 순회합니다. 현재 구조에서는 두 목록 중 하나라도 `null`이면 `/index`로 다시 요청합니다.

[로그인 처리](shareDiary/src/main/java/shareDiary/web/Login.java)에서는 사용자 정보를 세션에 저장합니다. [로그인 화면](shareDiary/src/main/webapp/login.jsp)과 메인 화면 사이의 이동 경로를 확인할 수 있습니다.

## 팀 프로젝트 범위

- 계정 관리, 로그인과 로그아웃
- 일기 작성, 공개 범위 설정, 일기 내보내기
- 공개 일기와 교환 일기, 게시판 검색과 댓글
- 관리자 접근 제어와 로그 조회

<details>
<summary>발표 자료와 역할 분담</summary>

디지털 데이터 융합 JAVA 응용 SW 개발자 전문과정 / A조 쉐다팀

선태영, 김샛별, 신청훈, 박진원, 백소영, 남소영

![Share Diary](docs/share-diary/01_share_diary_banner.png)
![프로젝트 소개](docs/share-diary/02_project_overview.png)
![담당 화면](docs/share-diary/04_my_role.png)
![주요 기능](docs/share-diary/07_feature_summary.png)

</details>

## 개발 환경과 실행 조건

- Java, Servlet, JSP, JDBC, JSTL, MariaDB, Apache Tomcat 9.0
- 화면은 HTML, CSS, JavaScript로 구현
- 개발 환경은 Windows 10과 Eclipse, 당시 서버 환경은 Ubuntu 20.04.2 LTS와 OpenJDK

Eclipse에서 [shareDiary](shareDiary/.project)를 기존 프로젝트로 가져온 뒤 Tomcat 9에 등록합니다. 실행하려면 MariaDB 연결 설정과 테이블이 필요합니다. 저장소에 DB 초기화용 SQL 파일은 포함하지 않았습니다.

<details>
<summary>시스템 구성과 사용 기술</summary>

![시스템 구성](docs/share-diary/05_architecture.png)
![사용 기술](docs/share-diary/03_tech_stack.png)

</details>
