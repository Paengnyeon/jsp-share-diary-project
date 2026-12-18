# Share Diary | JSP 일기 서비스

**메인 화면과 공통 메뉴 개발** · 2021.07 ~ 2021.08 · 팀 프로젝트

[공개 일기와 게시글 목록](shareDiary/src/main/webapp/index.jsp#L41-L89) · [로그인 상태별 메뉴](shareDiary/src/main/webapp/menu.jsp#L18-L36) · [일기장과 게시판 이동](shareDiary/src/main/webapp/banner.jsp)

개인 일기와 공개 일기를 쓰고, 두 사람이 교환 일기를 주고받는 사이트입니다. 메인 화면에서 공개 일기와 게시글을 각각 최대 5건, 10건까지 보여 주고 제목을 누르면 해당 글로 이동하도록 했습니다.

![메인 화면과 일기장](docs/share-diary/06_screens_collage.png)

## 메인 화면에서 최근 글을 보여 주는 방법

공개 일기에는 그날의 기분이, 게시판 글에는 사진과 댓글 수가 들어갑니다. 상세 페이지 주소도 달라서 [메인 화면](shareDiary/src/main/webapp/index.jsp)에서 JSTL의 `c:forEach`로 두 목록을 따로 출력했습니다.

| 영역 | 화면 처리 | 코드 |
| --- | --- | --- |
| 공개 일기 | 제목, 날짜, 기분을 한 링크로 묶어 일기 상세 화면으로 연결 | [일기 목록](shareDiary/src/main/webapp/index.jsp#L43-L53) |
| 게시판 | 사진이 없으면 기본 이미지 표시. 댓글이 있는 글만 제목 옆에 댓글 수 표시 | [게시글 목록](shareDiary/src/main/webapp/index.jsp#L67-L89) |
| 공통 메뉴 | 로그인 전에는 로그인과 회원가입, 로그인 후에는 교환 일기와 내 정보, 로그아웃 표시 | [메뉴](shareDiary/src/main/webapp/menu.jsp) |

[메인 서블릿](shareDiary/src/main/java/shareDiary/web/Index.java)은 [공개 일기](shareDiary/src/main/java/shareDiary/diary/DiaryDAO.java#L123-L138)와 [게시글](shareDiary/src/main/java/shareDiary/dao/BoardDAO.java#L25-L36)을 따로 조회합니다.

[로그인 화면](shareDiary/src/main/webapp/login.jsp)에서 인증을 마치면 [서버가 세션에 아이디를 저장합니다](shareDiary/src/main/java/shareDiary/web/Login.java#L41-L45). 공통 메뉴는 세션에 아이디가 있는지 보고 로그인 전후에 표시할 항목을 고릅니다.

[메인 화면](shareDiary/src/main/webapp/index.jsp#L5-L7)은 두 목록 중 하나라도 `null`이면 `/index`를 다시 요청합니다. 한쪽 조회가 계속 실패하면 다른 목록에 글이 있어도 메인 화면이 열리지 않을 수 있습니다.

[메인 화면 스타일](shareDiary/src/main/webapp/css/index.css) · [메뉴 스타일](shareDiary/src/main/webapp/css/menu.css) · [로그인 처리](shareDiary/src/main/java/shareDiary/web/Login.java)

## 개발 환경과 실행 조건

Java, Servlet, JSP, JDBC, JSTL과 MariaDB를 사용했습니다. 화면은 HTML, CSS, JavaScript로 작성했습니다.

Eclipse에서 [shareDiary](shareDiary/.project)를 기존 프로젝트로 불러와 Tomcat 9에 등록합니다. MariaDB 연결과 테이블을 준비한 뒤 애플리케이션의 `/index`를 엽니다. 저장소에 DB 초기화용 SQL 파일은 없습니다.

## 팀 프로젝트 범위

팀은 일기 작성과 공개 범위 설정, 내보내기, 교환 일기, 게시판 검색과 댓글, 계정 관리, 관리자 접근 제어와 로그 조회를 구현했습니다.

<details>
<summary>발표 자료와 역할 분담</summary>

디지털 데이터 융합 JAVA 응용 SW 개발자 전문과정 / A조 쉐다팀

선태영, 김샛별, 신청훈, 박진원, 백소영, 남소영

![Share Diary](docs/share-diary/01_share_diary_banner.png)
![프로젝트 소개](docs/share-diary/02_project_overview.png)
![담당 화면](docs/share-diary/04_my_role.png)
![주요 기능](docs/share-diary/07_feature_summary.png)

</details>

<details>
<summary>시스템 구성과 사용 기술</summary>

개발 환경은 Windows 10과 Eclipse, 서버 환경은 Ubuntu 20.04.2 LTS와 OpenJDK였습니다.

![시스템 구성](docs/share-diary/05_architecture.png)
![사용 기술](docs/share-diary/03_tech_stack.png)

</details>
