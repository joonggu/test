# 차이 분석 — 원본(2022)과 목표(Wagtail 8.1 · Django 6 · Python 3.12) 사이

- 작성일: 2026-12-08. 아무것도 고치거나 설치하지 않고 읽기만 했다.
- 읽은 것: `requirements/` · `bakerydemo/` 의 코드와 템플릿 · `.venv` 의 설치 목록과 패키지 메타데이터 · `notes/request.md` · `notes/keep.md`
- 공식 문서(2026-12-08에 읽음): Wagtail 「Upgrading Wagtail」 지원 표, Wagtail 8.0 · 8.1 릴리스 노트, Django 6.0 릴리스 노트
- 「확인」 열: **확인** = 파일, 명령 출력, 공식 문서로 직접 봤다 · **추측** = 직접 확인하지 못했다(기억하는 릴리스 노트나 추론에 기댄 것). 올린 뒤에 실제로 확인한다.
- 「막음/깨짐」 열: **막음** = 이것을 풀지 않으면 목표 판을 설치하거나 서버를 켤 수 없다 · **깨짐** = 켜지기는 해도 keep.md의 기능이 달라질 수 있다 · **참고** = 둘 다 아니다
- 「기능」 열의 번호는 `notes/keep.md` 의 줄 번호다.

## 지원 표에서 나오는 판 사슬 (공식 문서, 확인)

| Wagtail | Django | Python |
|---|---|---|
| 2.16 (지금) | 3.2, 4.0 | 3.7–3.10 |
| 5.2 LTS | 3.2, 4.1, 4.2, 5.0 | 3.8–3.12 |
| 7.2 | 4.2, 5.1, 5.2, 6.0 | 3.10–3.14 |
| 8.1 (목표) | 5.2, 6.0, 6.1 | 3.11–3.15 |

- Django 6.0은 Python 3.12, 3.13, 3.14만 지원한다(Django 6.0 릴리스 노트).
- 그래서 목표 조합 Wagtail 8.1 + Django 6.0 + Python 3.12는 지원 표 안에 있다. 반대로 지금 판에서 하나만 먼저 올릴 수 있는 길은 없다.

## 차이 표

| # | 구분 | 무엇 | 막음/깨짐 | 근거 | 기능 | 확인 |
|---|---|---|---|---|---|---|
| P1 | 패키지 | Django를 `>=4.0,<4.1` 로 묶어 두었다. 목표는 6.0 | 막음 | `requirements/base.txt:1` | 전부 | 확인 |
| P2 | 패키지 | Wagtail을 `>=2.16,<2.17` 로 묶어 두었다. 목표는 8.1 | 막음 | `requirements/base.txt:3` | 전부 | 확인 |
| P3 | 패키지 | Wagtail 2.16이 요구하는 범위: `Django<4.1` · `Pillow<10` · `Willow<1.5` · `django-taggit<3` · `django-modelcluster<6` · `django-treebeard<5` · `django-filter<22`. Wagtail만 따로 올릴 수 없다 | 막음 | `.venv/Lib/site-packages/wagtail-2.16.3.dist-info/METADATA` 의 `Requires-Dist` | 전부 | 확인 |
| P4 | 패키지 | Pillow 9.5.0(설치된 판)에는 Python 3.12용 설치 파일이 없다. 보안 취약점의 절반이 Pillow 몫이다 | 막음 | 설치 목록 `pillow 9.5.0`, 교안 1부 「겪는 문제」 | 31 (이미지) | 확인(판) · 추측(설치 파일 없음은 교안 기준) |
| P5 | 패키지 | Python 3.10.22로 만든 가상환경. Wagtail 8.1은 3.11+, Django 6.0은 3.12+가 필요하다 | 막음 | 설치된 판 `3.10.22` · `runtime.txt:1` `python-3.10.2` | 전부 | 확인 |
| P6 | 패키지 | `wagtailfontawesome 1.1.4` (`<1.2` 로 묶음)의 훅이 `wagtail.core` 와 `pkg_resources` 를 불러온다. Wagtail 5.0+에서는 `wagtail.core` 가 없고, 새 가상환경에는 `setuptools` 가 없을 수 있다. Wagtail은 시작할 때 `wagtail_hooks` 를 불러오므로 사이트 전체가 켜지지 않을 수 있다 | 막음 | `requirements/base.txt:4` · `.venv/.../wagtailfontawesome/wagtail_hooks.py:2,11,13` | 전부, 아이콘 5 · 4 | 확인(코드) · 추측(새 판에서 실패) |
| P7 | 패키지 | `django-debug-toolbar` 를 `>=3.2,<4` 로 묶어 두었다(설치는 3.8.1). Django 6을 지원하는 판이 아니다 | 막음 | `requirements/base.txt:5` · `settings/base.py:66,78` · `urls.py:5,24` | 전부 | 추측 |
| P8 | 패키지 | `django-dotenv==1.4.1` 은 오래된 패키지다. Django 6, Python 3.12에서 그대로 도는지 모른다 | 참고 | `requirements/base.txt:2` · `manage.py:5,9` · `wsgi.py:12,16` | 전부 | 추측 |
| P9 | 패키지 | 운영용 목록(`elasticsearch==5.5.3`, `psycopg2<3`, `whitenoise<5.1`, `boto3==1.9.189` 등)이 2019년 판에 묶여 있다 | 참고 (로컬 실습 범위 밖) | `requirements/production.txt:2-15` | — | 확인 |
| C1 | 코드 | `wagtail.core` 를 불러온다. 3.0에서 `wagtail` 로 이름이 바뀌었고, 옛 경로는 5.0에서 사라졌다 | 막음 | `urls.py:9` · `search/views.py:5` · `base/models.py:16-17` · `blog/models.py:14-15` · `breads/models.py:10-11` · `locations/models.py:9,11` · `base/blocks.py:3` · `navigation_tags.py:19` · `load_initial_data.py:8` | 전부 | 확인(코드) · 추측(사라진 판) |
| C2 | 코드 | `INSTALLED_APPS` 에 `'wagtail.core'` 가 있다. 지금은 `'wagtail'` 이다 | 막음 | `settings/base.py:60` | 전부 | 추측 |
| C3 | 코드 | `wagtail.admin.edit_handlers` 와 `StreamFieldPanel` · `ImageChooserPanel` · `SnippetChooserPanel` 을 쓴다. 3.0에서 `wagtail.admin.panels` 의 `FieldPanel` 로 바뀌었고, 5.0에서 사라졌다. 모델을 불러오다 실패하므로 관리 화면만이 아니라 사이트 전체가 안 켜진다 | 막음 | `base/models.py:8-15,19` · `blog/models.py:13,16,18` · `breads/models.py:7-9,14` · `locations/models.py:10,13` | 전부 | 확인(코드) · 추측(사라진 판) |
| C4 | 코드 | `wagtail.contrib.modeladmin` 을 쓴다. Wagtail 6.0에서 코어에서 빠졌다(별도 패키지 `wagtail-modeladmin`, 또는 snippets 뷰셋으로 옮김). 관리 화면용이지만 `wagtail_hooks.py` 를 불러오다 실패하면 사이트 전체가 안 켜진다 | 막음 | `base/wagtail_hooks.py:1-2,71-72` · `settings/base.py:57` | 전부 | 확인(코드) · 추측(빠진 판) |
| C5 | 코드 | 검색 기록에 `wagtail.search.models.Query` 를 쓴다. 5.0에서 `wagtail.contrib.search_promotions.models` 로 옮겨 갔다 | 막음 | `search/views.py:6,38-41` | 18 · 19 · 20 | 확인(코드) · 추측(옮긴 판) |
| C6 | 코드 | `StreamField(...)` 에 `use_json_field` 가 없다. 새 Wagtail은 StreamField를 JSON 필드로 다루므로, `makemigrations` 가 모델 4개 앱의 StreamField 마이그레이션을 새로 만든다 | 깨짐 (마이그레이션이 생김) | `base/models.py:124,174,306,350` · `blog/models.py:70` · `breads/models.py:101` · `locations/models.py:142` | 1 · 6 · 12 · 13 · 15 · 25 · 31 | 확인(코드) · 추측(마이그레이션 내용) |
| C7 | 코드 | `WAGTAILSEARCH_BACKENDS` 의 `'INDEX'` 옵션은 8.0에서 `'INDEX_PREFIX'` 로 바뀌었다 | 깨짐 (경고나 오류 가능) | `settings/base.py:179-184` | 18 · 19 | 확인(8.0 노트) · 추측(database 백엔드에 미치는 영향) |
| C8 | 코드 | `USE_L10N = True` 는 Django 5.0에서 없어진 설정이다. Wagtail 8.1도 이 설정을 쓰지 않게 정리했다 | 참고 (지우면 된다. 지역화는 늘 켜져 있어 결과는 같다) | `settings/base.py:152` | 15 (시각 표시) | 확인(Wagtail 8.1 노트) · 추측(Django 쪽 동작) |
| C9 | 코드 | `DEFAULT_AUTO_FIELD = "django.db.models.AutoField"` 를 직접 적어 두었다. Django 6.0은 기본값이 `BigAutoField` 로 바뀌지만, 적어 둔 덕분에 영향이 없다 | 참고 (그대로 둘 것) | `settings/base.py:91` · Django 6.0 노트 | 31 | 확인 |
| C10 | 코드 | 블로그 태그 길을 정규식 `@route(r'^tags/...')` 으로 만든다. 새 판에서도 정규식 길이 되는지 확인해야 한다 | 깨짐 가능 | `blog/models.py:181-183` | 10 · 11 | 추측 |
| C11 | 코드 | 매장 영업 상태가 시간대 없는 `datetime.now()` 로 정해진다. 판과는 상관없지만 테스트의 기대값이 시각에 따라 달라진다 | 참고 (테스트에서 시각 고정) | `locations/models.py:185-197` | 15 | 확인 |
| T1 | 템플릿 | `{% load wagtailfontawesome %}{% fontawesome_css %}` 에 기댄다. P6 패키지를 빼거나 바꾸면 이 태그가 없어져 모든 화면이 템플릿 오류를 낸다 | 깨짐 | `templates/includes/head.html:30-31` | 전부, 5 | 확인 |
| T2 | 템플릿 | 글꼴 아이콘(`fa fa-…`)으로 바닥글과 빵 부스러기의 아이콘을 그린다. CSS를 바꾸면 모양이 달라진다 | 깨짐 (모양) | `templates/includes/footer.html:9-27` · `templates/tags/breadcrumbs.html:11` | 4 · 5 | 확인 |
| T3 | 템플릿 | `{% image %}` 의 렌디션 파일 이름(예: `Anadama_bread_1.2e16d0ba.fill-180x180-c100.jpg`)이 새 판에서 달라질 수 있다. 화면을 HTML 그대로 비교하면 차이가 난다 | 깨짐 (비교 방법) | `templates/**` 의 `{% image %}` 줄들 · `bakerydemo/media/images/` | 1 · 6 · 8 · 13 · 24 | 추측 |
| T4 | 템플릿 | 문의 폼은 `{% for field in form %}{{ field }}` 로 그린다. Django 5.0+의 폼 렌더링 변화가 HTML에 영향을 줄 수 있다 | 깨짐 가능 | `templates/base/form_page.html:27-45` | 21 · 22 | 추측 |
| F1 | 프런트 | ☰ 메뉴 접기가 jQuery 1.12.4와 bootstrap.js 3.3.7에 기댄다. 저장소 안의 정적 파일이라 판 올리기로 깨지지는 않는다. 다만 지원이 끝난 JS다 | 참고 (올리기를 막지 않음) | `templates/base.html:42-43` · `templates/includes/header.html:8` · `static/js/` | 3 | 확인 |
| F2 | 프런트 | IE8용 html5shiv와 respond.js를 조건부 주석으로 넣는다. 지금 브라우저에는 영향이 없다 | 참고 | `templates/includes/head.html:43-47` | — | 확인 |
| F3 | 프런트 | 지도에 데모용 Google 지도 API 키를 코드에 적어 두었다 | 참고 (보안 메모) | `settings/base.py:176` · `location_page.html:109` | 17 | 확인 |
| D1 | 데이터 | 실제 DB(`bakerydemodb`)는 Wagtail 2.16의 마이그레이션 상태다. 8.1로 올리면 Wagtail · taggit · 내 앱의 마이그레이션이 이 DB에 한꺼번에 적용된다. 되돌리려면 올리기 전 복사본이 필요하다 | 깨짐 위험 | `settings/base.py:116-121` · 교안 1부 「돌아갈 기준점」 | 31 | 확인 |
| D2 | 데이터 | `Query` 가 search_promotions 앱으로 옮겨 가면서, 검색 기록 표(지금 `chocolate · london · circus · bread …`)도 함께 옮겨지는지 확인해야 한다 | 깨짐 위험 | `search/views.py:6` · DB `wagtailsearch_query` | 20 | 추측 |
| D3 | 데이터 | 검색 색인(database 백엔드)의 표 구조가 판마다 다를 수 있다. 올린 뒤 `update_index` 를 다시 돌리지 않으면 검색 결과가 비거나 달라질 수 있다 | 깨짐 | `settings/base.py:179-184` · `load_initial_data.py:42` | 18 · 19 | 추측 |
| D4 | 데이터 | 문의 제출 기록(FormSubmission, 지금 1건)과 폼 필드 5개가 그대로여야 한다 | 깨짐 위험 | `base/models.py:330-367` | 21 · 23 | 확인(지금 값) |
| A1 | API | 8.1에서도 v2 API는 그대로다. 다만 8.2부터 경고가 나고 9.0에서 사라진다 | 참고 (이번 목표에서는 막지 않음) | `api.py:1-15` · Wagtail 8.1 노트 | 27–30 | 확인 |
| A2 | API | v2 응답의 `meta` 키(목록 6개, 상세 11개)가 새 판에서 늘거나 바뀔 수 있다. 8.0은 v2에 리치 텍스트 HTML 직렬화를 더했다 | 깨짐 가능 | `api.py:13` · Wagtail 8.0 노트 | 27 · 28 · 29 | 추측 |
| A3 | API | `/sitemap.xml` 은 8.1부터 `WAGTAIL_I18N_ENABLED = True` 이면 모든 지역의 페이지를 넣는다. 지금 지역은 en 하나라 결과는 같을 것이다 | 참고 | `settings/base.py:189` · `urls.py:22` · Wagtail 8.1 노트 | 26 | 확인(노트) · 추측(결과) |

## 기능별 위험 (keep.md 기준)

| keep.md | 위험 | 관련 줄 |
|---|---|---|
| 1–2, 4–7 메뉴 · 공통 | 사이트가 켜지지 않는 위험(C1–C4, P6)이 풀리면 낮다. 아이콘 모양(T1–T2) | C1–C4 · P6 · T1 · T2 |
| 3 ☰ 메뉴 | 낮다. 정적 JS라 판과 무관하다 | F1 |
| 8–12 블로그 | 태그 길(C10), 본문 StreamField(C6) | C6 · C10 |
| 13–14 빵 | 본문 StreamField(C6), 그림 렌디션(T3) | C6 · T3 |
| 15–17 매장 | 시각에 따라 달라지는 기대값(C11), 시각 표시 형식(C8) | C8 · C11 |
| 18–20 검색 | **높다**: Query가 옮겨 감(C5 · D2), 색인을 다시 만들어야 함(D3), INDEX 옵션(C7) | C5 · C7 · D2 · D3 |
| 21–23 문의 | 폼 렌더링(T4), 제출 기록(D4) | T4 · D4 |
| 24–26 갤러리 · 기타 | 렌디션(T3), sitemap(A3) | T3 · A3 |
| 27–30 API | meta 키 변화(A2) | A2 |
| 31 데이터 | 한 번에 적용되는 마이그레이션(D1), StreamField 마이그레이션(C6) | C6 · D1 · D2 |

## 메모

- 교안의 `py -3.12 ..\setup\kituv.py pip list -p .venv` 는 이 PC에서 `No runtime installed that matches 3.12` 로 실패했다. 이 PC의 `py` 런처에 3.12가 없기 때문이다. 대신 키트의 Python(`..\.tools\python\cpython-3.12.16-windows-x86_64-none\python.exe ..\setup\kituv.py pip list -p .venv`)으로 같은 목록을 봤다(패키지 38개).
- 「추측」인 줄 가운데 C1–C5의 사라진 판은 Wagtail 3.0 · 5.0 · 6.0 릴리스 노트에서 확인할 수 있다. 다만 이번에 직접 읽은 것은 8.0 · 8.1 노트뿐이다.
