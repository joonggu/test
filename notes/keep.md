# 지킬 기능 체크리스트

한 줄 = 「유저가 하는 일 → 보이는 결과」. 이 목록이 4부의 기능 중심 테스트가 된다.

- 확인한 날: 2026-12-08, 원본(Python 3.10.22 · Django 4.0.10 · Wagtail 2.16.3)
- 확인 방법: DB **복사본**에 Django 테스트 클라이언트로 요청을 보내 응답 HTML · JSON을 읽었다. 실제 `bakerydemodb`에는 쓰지 않았다(검색과 문의가 DB에 기록을 남기기 때문).
- 표시: ✅ 응답으로 확인함 · 👀 브라우저에서 사람이 볼 것(JS 동작 · 모양)
- 「요청」 열: R = `notes/request.md`의 여덟 줄에서 온 줄, + = 2부에서 더한 줄

## 메뉴 · 공통

| # | 요청 | 유저가 하는 일 → 보이는 결과 | 확인 | 근거 |
|---|---|---|---|---|
| 1 | R | 홈 `/` 을 연다 → 제목 「Welcome to the Wagtail Bakery!」 | ✅ | `templates/base/home_page.html` |
| 2 | R | 위 메뉴를 본다 → Breads · Locations · Blog · Gallery · Contact Us · About 순서로 6개, 모두 열린다(200) | ✅ | `base/templatetags/navigation_tags.py:56` · `templates/tags/top_menu.html` |
| 3 | R | 창을 좁혀 ☰ 단추를 누른다 → 메뉴가 펼쳐지고, 다시 누르면 접힌다 | 👀 (단추와 `data-toggle="collapse"`는 ✅) | `templates/includes/header.html:8` · `templates/base.html:42-43` |
| 4 | + | 하위 페이지를 연다 → 위에 빵 부스러기 길(홈 아이콘 → 상위 페이지)이 보인다 | ✅ | `navigation_tags.py:95` · `templates/tags/breadcrumbs.html` |
| 5 | + | 아무 화면의 아래를 본다 → 바닥글 「Copyright The Wagtail Bakery, 2019…」와 GitHub · Twitter · 링크 아이콘 | ✅ (아이콘 모양은 👀) | `navigation_tags.py:110` · `templates/includes/footer.html:9-27` |
| 6 | + | 홈을 내려 본다 → 소개 영역과 Breads · Locations · Blog 세 묶음(묶음마다 하위 글 카드) | ✅ | `base/models.py:203-249` · `home_page.html` |
| 7 | + | 없는 주소(`/no-such-page/`)를 연다 → 404 화면 | ✅ | `templates/404.html` |

## 블로그

| # | 요청 | 유저가 하는 일 → 보이는 결과 | 확인 | 근거 |
|---|---|---|---|---|
| 8 | R | `/blog/` 를 연다 → 글 6개가 발행일 최신순: The Great Icelandic Baking Show → Desserts with Benefits → Bread and Circuses → The Joy of (Baking) Soda → The Greatest Thing Since Sliced Bread → Tracking Wild Yeast | ✅ | `blog/models.py:170-175` |
| 9 | R | `/blog/` 의 태그 단추를 본다 → baking · dessert · fermentation · fire · grain · sandwich · soda · yeast (가나다순) | ✅ | `blog/models.py:213-219` · `blog_index_page.html:16-19` |
| 10 | R | 태그 `baking` 을 누른다 → 「Viewing all blog posts by baking」과 그 태그의 글(The Greatest Thing Since Sliced Bread)만 남는다 | ✅ | `blog/models.py:181-198` |
| 11 | + | 없는 태그 주소(`/blog/tags/no-such-tag/`)를 연다 → `/blog/` 로 돌아가고 「There are no blog posts tagged with "no-such-tag"」 알림 | ✅ | `blog/models.py:185-191` · `templates/includes/messages.html` |
| 12 | + | 글 하나를 연다 → 저자(사진 · 이름), 발행일, 본문, 태그 단추가 보인다 (예: Icelandic → Lightnin' Hopkins, grain · fermentation) | ✅ | `blog/models.py:95-123` · `blog_page.html:17-38` |

## 빵

| # | 요청 | 유저가 하는 일 → 보이는 결과 | 확인 | 근거 |
|---|---|---|---|---|
| 13 | R | 빵 하나를 연다 → 원산지(Origin)와 종류(Type)가 보인다 (예: Anpan → Japan · Sweet bun) | ✅ | `breads/models.py:104-122` · `bread_page.html:32-41` |
| 14 | + | `/breads/` 를 연다 → 빵 11개가 첫 발행 최신순, 한 쪽 12개씩. `?page=2` 처럼 없는 쪽은 마지막 쪽을 보여 준다 | ✅ | `breads/models.py:182-204` |

## 매장

| # | 요청 | 유저가 하는 일 → 보이는 결과 | 확인 | 근거 |
|---|---|---|---|---|
| 15 | R | 매장 하나를 연다 → 요일별 영업시간 7줄과 영업 상태 문구 「This location is currently open」 또는 「Sorry, this location is currently closed」 | ✅ | `locations/models.py:180-197` · `location_page.html:22-55` |
| 16 | + | `/locations/` 를 연다 → 매장 6곳이 이름순: Akranes · Hofn · London · New York · Reykjavik · Wellington | ✅ | `locations/models.py:114-119` |
| 17 | + | 매장 화면 → 주소와 지도 영역(Google 지도 스크립트) | ✅ (지도 표시는 👀, 외부 API 키 필요) | `location_page.html:70, 90-109` |

주의: 영업 상태는 **지금 시각**(시간대 없는 `datetime.now()`)으로 정해진다. 테스트에서는 시각을 고정해야 한다.

## 검색

| # | 요청 | 유저가 하는 일 → 보이는 결과 | 확인 | 근거 |
|---|---|---|---|---|
| 18 | R | `bread` 를 검색한다 → 6건: Bread Bagel · Bread Black bread · Blog post: Bread and Circuses · The Great Icelandic Baking Show · The Joy of (Baking) Soda · The Greatest Thing Since Sliced Bread | ✅ | `search/views.py:26-36` · `search_results.html:14-27` |
| 19 | + | 맞는 것이 없는 말(`zzzz`)을 검색한다 → 「No results found」 / 빈 검색 → 「You didn’t search for anything!」 | ✅ | `search_results.html:33-36` |
| 20 | + | 검색한다 → 검색어가 인기 검색어 기록(Query)에 남는다 (화면에는 안 보임) | ✅ | `search/views.py:38-41` |

## 문의

| # | 요청 | 유저가 하는 일 → 보이는 결과 | 확인 | 근거 |
|---|---|---|---|---|
| 21 | R | `/contact-us/` 에서 Subject · Your Name · Your Email · Purpose(선택) · Body를 채워 보낸다 → 감사 화면 | ✅ | `base/models.py:342-367` · `form_page_landing.html` |
| 22 | + | 빈 채로 보낸다 → 같은 화면에 「required」 오류가 보이고 보내지지 않는다 | ✅ | `form_page.html:29-45` |
| 23 | + | 문의를 보낸다 → 제출 기록(FormSubmission)이 DB에 하나 늘고, 메일(us@example.com 앞)이 나간다 (개발 설정은 콘솔 출력) | ✅ | `settings/dev.py:5` · `AbstractEmailForm` |

## 갤러리 · 기타 화면

| # | 요청 | 유저가 하는 일 → 보이는 결과 | 확인 | 근거 |
|---|---|---|---|---|
| 24 | + | `/gallery/` 를 연다 → 선택된 컬렉션의 그림 격자 | ✅ (200) | `base/models.py:286-327` · `gallery_tags.py:9` |
| 25 | + | `/about/` 를 연다 → 소개 본문 | ✅ (200) | `base/models.py:106-131` |
| 26 | + | `/sitemap.xml` 을 연다 → 페이지 목록 XML | ✅ (200) | `urls.py:22` |

## 외부 연동 API

| # | 요청 | 유저가 하는 일 → 보이는 결과 | 확인 | 근거 |
|---|---|---|---|---|
| 27 | R | `/api/v2/pages/` → `meta.total_count` 30, 항목 키 `id · meta · title`, `meta` 키 `type · detail_url · html_url · slug · first_published_at · locale` | ✅ | `api.py:13` |
| 28 | + | `/api/v2/pages/<id>/` → `meta` 에 `show_in_menus · seo_title · search_description · alias_of · parent` 까지 | ✅ | `api.py:13` |
| 29 | + | `/api/v2/images/` → 37개, `meta` 키 `type · detail_url · tags · download_url` / `/api/v2/documents/` → 0개 | ✅ | `api.py:14-15` |
| 30 | + | `?type=blog.BlogPage&fields=*` → 6개. 모델에 `api_fields` 가 없어 본문 필드는 나오지 않는다 | ✅ | `blog/models.py` (`api_fields` 없음) |

## 데이터

| # | 요청 | 유저가 하는 일 → 보이는 결과 | 확인 | 근거 |
|---|---|---|---|---|
| 31 | R | DB를 센다 → 페이지 31(루트 포함, API에는 30) · 이미지 37 · 지역(Locale) en 하나 | ✅ | `bakerydemodb` |

## 범위 밖으로 둔 것

- 관리 화면(`/admin/`, `/django-admin/`): 1부에서 범위 밖으로 정했다. 다만 관리용 코드(`wagtail_hooks.py`)가 올린 뒤 **불러오다 실패하면 사이트 전체가 안 켜지므로**, 그 점은 차이 분석에서 다룬다.
- `/__debug__/`, `/test404/`, `/test500/`: 개발용 주소.
