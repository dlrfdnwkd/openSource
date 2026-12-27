<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/banner-dark.svg">
  <img src="docs/images/banner-light.svg" alt="가계부. 달력에 지출, 수입, 일정을 적는 프로그램. Java · JavaFX · MySQL" width="100%">
</picture>

# 가계부

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![JavaFX](https://img.shields.io/badge/JavaFX-4B5563?style=flat-square) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

달력에 지출, 수입, 일정을 적고 목표 금액과 비교하는 데스크톱 프로그램입니다. 2018년 6월에 오픈소스 달력 라이브러리를 활용해 세 명이 함께 만들었습니다.

## 할 수 있는 일

| 화면 | 기능 |
|---|---|
| 달력 | 날짜별 지출, 수입, 일정 보기 |
| 입력, 편집 | 종류, 날짜, 유형, 제목, 금액, 내용 기록 |
| 예산 | 유형별(생활, 교통, 기타) 지출과 목표 금액 |
| 보고서 | 달마다 지출과 수입 정리 |
| 계정 | 가입, 로그인, 찾기, 내 정보 수정 |

## 내가 한 부분
달력, 로그인, 지출·수입·일정 입력, 목표 금액, 월별 보고서의 화면과 동작을 맡았습니다. DB 코드(`*DAO`)는 팀원이 썼습니다.

## 구조

| 폴더 | 하는 일 |
|---|---|
| `OpenSouce/src/view` | 화면 배치(FXML) |
| `OpenSouce/src/controller` | 화면의 동작. 시작점은 `Main` |
| `OpenSouce/src/model` | 데이터와 DB 코드(`*DAO`) |
| `OpenSouce/lib` | CalendarFX, ControlsFX, MySQL 드라이버 등 |

`Hello2`, `git연습.c`, `test.txt` 등은 함께 작업하는 방법을 익히며 남긴 연습 파일입니다.

## 실행하려면
- JavaFX가 들어 있는 JDK 8과 이클립스로 `OpenSouce` 프로젝트를 엽니다.
- MySQL이 필요합니다. **테이블을 만드는 SQL은 저장소에 없습니다.** `*DAO.java`의 쿼리를 보고 만들고, 접속 주소와 사용자도 그곳에서 바꿉니다. DB 비밀번호는 환경 변수 `DB_PASSWORD`에 꼭 넣어야 합니다.

## 라이선스
[GPL-3.0](LICENSE)
