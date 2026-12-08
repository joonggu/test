# 문제 기록 (초안) — 풀 문제를 골라 적는다

- 기준: `notes/gap.md` 에서 **올리기를 막는 줄**과 **`notes/keep.md` 의 기능을 깨뜨릴 수 있는 줄**만 문제로 올렸다. 그 밖의 줄은 맨 아래 「올리지 않은 줄」에 이유와 함께 모았다.
- 초안이다. 무엇을 풀지는 사람이 고른다. 「고름」 칸을 채운다.
- 확인 명령은 PowerShell 표기다. `<새venv>` 는 4부에서 만들 Python 3.12 가상환경의 경로다(예: `.venv312`).

## 함께 풀어야 하는 묶음

- **묶음 A (설치와 시작)**: #1–#6. 하나만 풀면 다른 것 때문에 설치되지 않거나 서버가 켜지지 않는다. 목표 판으로 한 번에 올리면서 같이 푼다.
- **묶음 B (검색)**: #7 · #8. Query가 옮겨 가는 것과 색인을 다시 만드는 것이 같은 기능(keep 18–20)에 걸린다.
- 나머지(#9–#14)는 묶음 A가 풀린 뒤에야 확인할 수 있다.

## 문제

| # | 고름 | 문제 | 근거 (gap.md · 파일:줄) | 완료 상태 | 확인 방법 |
|---|---|---|---|---|---|
| 1 | ☐ | 의존성이 2022년 판에 묶여 있어 목표 판을 설치할 수 없다 | P1 · P2 · P3 — `requirements/base.txt:1,3`, `wagtail-2.16.3.dist-info/METADATA` | 의존성 파일이 Wagtail 8.1 · Django 6.0을 가리키고, 새 가상환경에 충돌 없이 설치된다 | `<새venv>\Scripts\python.exe -c "import sys,django,wagtail;print(sys.version.split()[0],django.__version__,wagtail.__version__)"` → `3.12.x 6.0.x 8.1.x` |
| 2 | ☐ | Python 3.10 가상환경이라 Wagtail 8.1 · Django 6.0이 설치되지 않는다. Pillow 9.5도 3.12용이 없다 | P4 · P5 — 설치된 판 `3.10.22` · `pillow 9.5.0`, `runtime.txt:1` | Python 3.12 새 가상환경에 Pillow 10 이상이 깔린다. 원본 `.venv` 는 그대로 남는다 | 위 명령 + `kituv.py pip list -p <새venv>` 에서 pillow 판, 원본 `.venv` 의 목록은 38개 그대로 |
| 3 | ☐ | `wagtail.core` 경로와 `INSTALLED_APPS` 의 `'wagtail.core'` 가 사라진 이름이다 | C1 · C2 — `urls.py:9`, `search/views.py:5`, `*/models.py`, `base/blocks.py:3`, `navigation_tags.py:19`, `load_initial_data.py:8`, `settings/base.py:60` | 저장소에 `wagtail.core` 가 한 곳도 없다 | `git grep -n "wagtail.core"` → 결과 없음. `manage.py check` 통과 |
| 4 | ☐ | 옛 편집 패널(`edit_handlers`, `StreamFieldPanel` · `ImageChooserPanel` · `SnippetChooserPanel`)이 사라져 모델을 불러오지 못한다 | C3 — `base/models.py:8-19`, `blog/models.py:13-18`, `breads/models.py:7-14`, `locations/models.py:10-13` | 모델이 `wagtail.admin.panels` 의 패널만 쓴다 | `git grep -nE "edit_handlers|StreamFieldPanel|ImageChooserPanel|SnippetChooserPanel"` → 결과 없음. `manage.py check` 통과 |
| 5 | ☐ | `wagtail.contrib.modeladmin` 이 코어에서 빠져 `wagtail_hooks.py` 를 불러오다 시작이 실패한다(관리 화면은 범위 밖이지만 사이트 전체에 영향) | C4 — `base/wagtail_hooks.py:1-2,71-72`, `settings/base.py:57` | 서버가 켜지고, 이 훅이 없어도 되든 바뀌든 유저 화면에는 차이가 없다. 어떻게 할지(지우기 · `wagtail-modeladmin` · snippets 뷰셋)는 사람이 정한다 | `<새venv>\Scripts\python.exe manage.py check` 통과, `runserver 8040` 후 `/` 200 |
| 6 | ☐ | `wagtailfontawesome 1.1.4` 의 훅이 `wagtail.core` · `pkg_resources` 를 불러와 시작이 실패할 수 있다. 템플릿의 `{% fontawesome_css %}` 가 이 패키지에 기댄다 | P6 · T1 · T2 — `requirements/base.txt:4`, `wagtailfontawesome/wagtail_hooks.py:2,11,13`, `templates/includes/head.html:30-31`, `footer.html:9-27`, `breadcrumbs.html:11` | 서버가 켜지고, 바닥글과 빵 부스러기의 아이콘이 원본과 같은 모양으로 보인다 | `/` 200, 브라우저에서 바닥글 아이콘 3개와 빵 부스러기 홈 아이콘을 원본과 나란히 비교 |
| 7 | ☐ | 검색 기록 `Query` 가 `wagtail.contrib.search_promotions` 로 옮겨 갔다. 기존 검색 기록도 따라와야 한다 | C5 · D2 — `search/views.py:6,38-41`, DB `wagtailsearch_query` | `/search/?q=bread` 가 200이고, 검색어가 기록되며, 올리기 전의 기록(chocolate · london · circus · bread …)이 남아 있다 | 검색 후 `manage.py shell -c "from wagtail.contrib.search_promotions.models import Query;print(list(Query.objects.values_list('query_string',flat=True)))"` |
| 8 | ☐ | 검색 색인 구조가 바뀌어 다시 만들지 않으면 검색 결과가 달라질 수 있다. `INDEX` 옵션 이름도 바뀌었다 | D3 · C7 — `settings/base.py:179-184`, `load_initial_data.py:42` | `bread` 검색이 keep 18의 6건과 같고, `zzzz` 는 「No results found」 | `manage.py update_index` 뒤 `/search/?q=bread` 결과를 keep 18과 견준다 |
| 9 | ☐ | StreamField가 JSON 필드로 바뀌며 마이그레이션이 새로 생긴다. 본문 내용이 그대로여야 한다 | C6 — `base/models.py:124,174,306,350`, `blog/models.py:70`, `breads/models.py:101`, `locations/models.py:142` | 새 마이그레이션이 커밋되어 있고, 올린 뒤 `makemigrations --check` 가 변경 없음. 글 · 빵 · 매장 · 홈의 본문이 원본과 같다 | `manage.py makemigrations --check --dry-run` → `No changes detected`, 블로그 글 하나와 빵 하나의 본문을 원본과 비교 |
| 10 | ☐ | 실제 DB에 2.16→8.1 마이그레이션이 한꺼번에 적용된다. 실패하거나 데이터가 바뀌면 돌아갈 곳이 필요하다 | D1 · D4 — `settings/base.py:116-121` | 올리기 전 DB 복사본이 있다. 올린 뒤 페이지 31 · 이미지 37 · 문의 제출 1 · 폼 필드 5가 그대로다 | 복사본 파일 존재 확인, `manage.py shell -c` 로 `Page`·`Image`·`FormSubmission` 수 세기 |
| 11 | ☐ | 블로그 태그 길이 정규식 `@route` 다. 새 판에서 태그 주소가 그대로 되는지 확인해야 한다 | C10 — `blog/models.py:181-183` | `/blog/tags/baking/` 이 그 태그 글만, 없는 태그는 `/blog/` 로 돌아가며 알림 | keep 10 · 11을 브라우저나 테스트로 |
| 12 | ☐ | 문의 폼의 HTML이 Django 5+ 폼 렌더링 변화로 달라질 수 있다 | T4 — `templates/base/form_page.html:27-45` | 필드 5개(Subject · Your Name · Your Email · Purpose · Body)가 원본과 같은 순서와 이름으로 보이고, 보내면 감사 화면 · 빈 채로 보내면 오류 | keep 21–23 |
| 13 | ☐ | 외부 연동 API의 `meta` 키가 새 판에서 늘거나 바뀔 수 있다 | A2 — `api.py:13` | `/api/v2/pages/` 목록 키 6개 · 상세 키 11개 · 이미지 키 4개가 keep 27–29와 같다 | `Invoke-RestMethod http://127.0.0.1:8040/api/v2/pages/` 결과를 keep 27과 비교 |
| 14 | ☐ | 그림 렌디션 파일 이름이 바뀌면 「화면이 원본과 같다」를 HTML 글자 그대로는 비교할 수 없다 | T3 — `templates/**` 의 `{% image %}`, `bakerydemo/media/images/` | 비교 기준을 정했다(예: 그림 주소는 이름 앞부분과 크기만 본다). 화면의 그림이 모두 뜬다 | 화면마다 `<img>` 의 주소가 200을 돌려주는지, 브라우저로 원본과 나란히 비교 |

## 올리지 않은 줄

| gap.md | 이유 |
|---|---|
| P7 django-debug-toolbar | 막을 가능성은 있지만 #1의 의존성 정리에 들어간다(새 판으로 올리거나 개발용으로 뺀다). 따로 문제로 두지 않았다 |
| P8 django-dotenv | 추측뿐이고 근거가 약하다. #1 설치 때 실패하면 그때 올린다 |
| P9 운영용 목록 | 로컬 실습 범위 밖이다(`requirements/base.txt` 만 쓴다) |
| C8 `USE_L10N` | 지워도 결과가 같다. 고치면 좋지만 기능을 깨지 않는다 |
| C9 `DEFAULT_AUTO_FIELD` | 이미 직접 적어 두어서 영향이 없다. 그대로 둔다 |
| C11 `datetime.now()` | 판과 무관하다. 4부 테스트에서 시각을 고정하는 일로 다룬다 |
| F1 jQuery · bootstrap.js | 저장소 안의 정적 파일이라 올리기를 막지도 깨지도 않는다. 지원이 끝난 JS를 바꾸는 일은 이번 목표 뒤의 별도 과제다 |
| F2 html5shiv · respond | 지금 브라우저에 영향이 없다 |
| F3 Google 지도 키 | 보안 메모다. 판 올리기와 무관하다 |
| A1 v2 API 사라질 예정 | 8.1에서는 그대로다. 8.2 이후의 과제다 |
| A3 sitemap 지역 | 지역이 en 하나라 결과가 같을 것이다. #13과 함께 sitemap 응답만 한 번 견줘 본다 |
