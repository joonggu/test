# 검증 기준: bakerydemo를 Wagtail 8.1 · Django 6.0 · Python 3.12로

- 이 문서는 판을 올리기 **전에** 쓴 완료 기준이다. 올리는 동안 이 기준을 고치지 않는다. 고쳐야 하면 사람이 정하고, `notes/decisions.md`에 까닭을 적는다.
- 근거 문서: `notes/request.md`(요청) · `notes/keep.md`(지킬 기능 31줄) · `notes/gap.md`(차이 분석) · `notes/problems.md`(풀 문제)

| 절 | 채우는 때 | 채우는 사람 |
|---|---|---|
| 목표 · 완료 기준 · 변경 범위 | 3부(지금) | Claude 초안, 사람이 확인 |
| 유지할 기능 표의 「테스트」 칸 | 4부 기능 고정 | `feature-tests` 스킬, 사람이 확인 |
| 결과 칸 | 4부 완료 확인 | 사람이 직접 본 값 |

## 목표

올리기가 끝나면 아래가 참이다.

| 구성 | 지금(원본 `.venv`) | 목표(`.venv312`) |
|---|---|---|
| Python | 3.10.22 | 3.12.x |
| Django | 4.0.10 | 6.0.x |
| Wagtail | 2.16.3 | 8.1.x |
| Pillow | 9.5.0 | 지원되는 판(10 이상) |

## 유지할 기능

`notes/keep.md`의 31줄이 모두 지킬 기능이다. 줄마다 테스트가 하나 이상 붙는다(4부). 테스트 이름은 `test_k<번호>_…`다.

| keep 줄 | 묶음 | 위험(gap.md) | 테스트 (4부에 채움) |
|---|---|---|---|
| 1–7 | 메뉴 · 공통 | 시작 실패(C1–C4 · P6), 아이콘(T1 · T2) | |
| 8–12 | 블로그 | StreamField(C6), 태그 길(C10) | |
| 13–14 | 빵 | StreamField(C6), 렌디션(T3) | |
| 15–17 | 매장 | 시각 고정(C11), 시각 표시(C8) | |
| 18–20 | 검색 | **높음**: Query 이동(C5 · D2), 색인(D3), INDEX(C7) | |
| 21–23 | 문의 | 폼 렌더링(T4), 제출 기록(D4) | |
| 24–26 | 갤러리 · 기타 | 렌디션(T3), sitemap(A3) | |
| 27–30 | 외부 연동 API | meta 키(A2) | |
| 31 | 데이터 | 마이그레이션(C6 · D1 · D2) | |

- 테스트 · 확인으로 덮지 못하는 줄(☰ 메뉴가 실제로 펼쳐지는지 · 아이콘 모양 · 지도)은 사람이 브라우저에서 원본과 나란히 본다(아래 완료 기준 5).

## 완료 기준

사람이 직접 돌리고 본다. 모두 참이어야 끝이다.

| # | 기준 | 명령 · 할 일 | 기대하는 결과 | 결과 |
|---|---|---|---|---|
| 1 | 목표 판으로 돈다 | `.\.venv312\Scripts\python.exe --version` · `.\.venv312\Scripts\python.exe -m pip show wagtail django` | `Python 3.12.x` · `Version: 8.1.x` · `Version: 6.0.x` | |
| 2 | 의존성이 맞물린다 | `.\.venv312\Scripts\python.exe -m pip check` | `No broken requirements found.` | |
| 3 | 점검과 마이그레이션 | `.\.venv312\Scripts\python.exe manage.py check` · `… makemigrations --check --dry-run` | `System check identified no issues` · `No changes detected` | |
| 4 | 기능 테스트가 모두 통과한다 | `.\.venv312\Scripts\python.exe manage.py test` | 실패 0, 테스트 수가 `baseline-tests` 때와 같다 | |
| 5 | 화면이 원본과 같다 | 원본 서버와 새 서버를 나란히 켜고 1부의 화면(`/` · `/blog/` · 태그 · `/breads/` · 빵 하나 · `/locations/` · 매장 하나 · `/search/?q=bread` · `/contact-us/` · ☰ 메뉴)을 본다 | 글자 · 순서 · 그림 · 아이콘 · ☰ 동작이 같다 | |
| 6 | API와 데이터가 그대로다 | 테스트(keep 27–31) + 실제 DB를 올린 뒤 페이지 · 이미지 수 세기 | 페이지 31 · 이미지 37 · 문의 제출 기록 수가 올리기 전 복사본과 같다 | |
| 7 | 테스트와 기대값이 그대로다 | `git diff baseline-tests -- tests/` | 출력 없음 | |
| 8 | 기준점과 결과가 커밋되어 있다 | `git log --oneline` · `git tag` · `git status` | `harness` · `baseline-tests` 태그와 올린 커밋이 있고, 남은 변경이 없다 | |
| 9 | 원본이 그대로다 | `& ..\.tools\python\cpython-3.12.16-windows-x86_64-none\python.exe ..\setup\kituv.py pip list -p .venv` · `..\bakerydemodb.before` 존재 | 원본 `.venv`는 38개 그대로(Wagtail 2.16.3), DB 복사본이 있다 | |

## 변경 범위

| 고쳐도 되는 파일 | 까닭 |
|---|---|
| `requirements/base.txt` (묻고) | 목표 판 (problems #1) |
| `bakerydemo/**/*.py` (설정 · 모델 · 뷰 · 훅 · 템플릿 태그 · URL) | import 경로 · 패널 · modeladmin · Query (#3–#5 · #7) |
| `bakerydemo/*/migrations/` 에 **새** 마이그레이션 추가 | StreamField 등 판 변화로 생기는 것 (#9). 기존 마이그레이션 파일은 고치지 않는다 |
| `bakerydemo/templates/**` | 판 변화로 템플릿 태그가 바뀐 곳만 (#6 · #12) |
| `runtime.txt` | 실행 Python 판 표기 |
| `notes/**` | 기록 · 판단 |

| 고치면 안 되는 파일 | 까닭 |
|---|---|
| `tests/**` (`baseline-tests` 뒤) · `tests/expected/**` | 기준점이다 |
| `harness/CONTRACT.md` | 이 기준 자체 |
| `bakerydemo/*/migrations/` 의 기존 파일 | 실제 DB의 이력과 어긋난다 |
| `bakerydemo/base/fixtures/**` · `bakerydemo/static/**` | 예제 데이터와 프런트는 이번 범위 밖이다 |
| `.venv/` · `bakerydemodb`(사람의 승인 없이) | 원본과 실제 DB |
| `requirements/production.txt` · Docker · Vagrant · Heroku 파일 | 로컬 실습 범위 밖이다(gap P9) |

## 하지 말 것

- 테스트가 통과하도록 테스트나 기대값을 바꾸는 것
- 올리기와 상관없는 정리, 서식 변경, 새 기능, jQuery · bootstrap 교체
- 커밋 · 태그 · push (사람이 한다)
