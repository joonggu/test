# 하네스 점검: 막지 못하는 구멍 (2026-12-08)

점검 대상: `CLAUDE.md` · `.claude/settings.json` · `.claude/settings.local.json` · `harness/CONTRACT.md`. 구멍은 **고치지 않았다.** 막을지는 사람이 정한다.

권한의 우선순위는 deny > ask > allow다. 「확인 창」은 사람이 Yes를 눌러야 실행된다는 뜻이다.

| # | 점검 | 막는 것 | 남은 구멍 (근거) | 막을 규칙 · 방법 (제안) |
|---|---|---|---|---|
| 1 | 기대값 파일을 고칠 길 | `Edit(tests/expected/**)` deny: Claude의 편집 · 쓰기 도구는 막힌다 | **명령으로 쓰는 길은 막지 못한다.** `Set-Content` · `Copy-Item` · `python -c "open(...).write"` · 추출 스크립트 다시 돌리기 · `git checkout <ref> -- tests/expected` 등. Edit 규칙은 셸 명령에 적용되지 않는다. 이런 명령은 allow에 없어 확인 창이 뜨지만, 사람이 무심코 Yes를 누르면 뚫린다 | (a) 완료 기준 7 `git diff baseline-tests -- tests/`로 사후에 반드시 잡는다(이미 넣음). (b) deny에 `Bash(*tests/expected*)` · `PowerShell(*tests/expected*)`, `Bash(git checkout*)` · `PowerShell(git checkout*)` · `git restore*`를 더한다. 단, 경로를 쪼개 쓰면 여전히 피할 수 있다(추측) |
| 2 | 테스트 파일을 고칠 길 | `Edit(tests/**)` ask | `baseline-tests` 뒤에도 ask라서 Yes를 누르면 고쳐진다 | 기준점 커밋 뒤 `Edit(tests/**)`를 ask에서 deny로 옮긴다 |
| 3 | 원본 가상환경(`.venv`)을 바꿀 길 | `Edit(.venv/**)` deny, `.venv\Scripts\python.exe -m pip*` deny, `kituv.py pip install … -p .venv` deny, `*pip install*` ask | `.venv\Scripts\pip.exe install …`, `uv pip install --python .venv …`, `Remove-Item .venv` 같은 명령은 deny에 걸리지 않는다. 확인 창은 뜬다 | deny에 `Bash(*.venv/Scripts/pip*)` · `PowerShell(*.venv\\Scripts\\pip*)` · `*Remove-Item*.venv*`를 더한다. 끝에 완료 기준 9로 확인한다 |
| 4 | 실제 DB(`bakerydemodb`)를 바꿀 길 | `migrate` · `runserver` · `loaddata` · `flush` · `load_initial_data` · `update_index` ask | `manage.py shell -c "…"`, `createsuperuser`, `Copy-Item … bakerydemodb`, 임의의 Python 스크립트로 쓰는 길은 규칙이 없다(확인 창만 뜬다). `Edit(bakerydemodb)` deny는 바이너리라 사실상 의미가 없다 | ask에 `*manage.py shell*` · `*createsuperuser*`를 더한다. 4부에서 마이그레이션 전에 `..\bakerydemodb.before`를 사람이 만든다 |
| 5 | 「됐다」를 무엇으로 확인하나 | `harness/CONTRACT.md` 완료 기준 1–9(명령과 기대 결과) | 기준 4의 「테스트 수가 baseline 때와 같다」는 그 수를 적어 둘 곳이 아직 없다 | 기준점 커밋 때 테스트 수를 `notes/decisions.md`나 커밋 메시지에 적는다 |
| 6 | 커밋에 셋업 파일이 끼나 | `.gitignore`가 `.venv*/` · `bakerydemodb` · `.claude/settings.local.json` · `__pycache__` · `bakerydemo/media/*`를 무시한다(`git check-ignore`로 확인함) | `.claude/plans/`(plan mode를 쓰면 생김)는 무시되지 않는다. `git add -A`로 한꺼번에 담으면 낄 수 있다 | `git add`할 때 경로를 하나씩 적는다. 필요하면 `.gitignore`에 `.claude/plans/`를 더한다 |
| 7 | 커밋 · 태그 | `git commit*` · `git tag *` · `git push*` · `git reset --hard*` · `git clean*` deny | `git stash` · `git checkout -- <파일>`로 작업을 지우거나 되돌리는 길은 규칙이 없다(확인 창만 뜬다) | deny에 `git stash drop*` · `git checkout --*`를 더한다 |
| 8 | 권한 모드 | `defaultMode: "default"`: 규칙에 없는 명령은 모두 확인 창 | **auto 모드나 권한을 건너뛰는 모드로 Claude를 켜면** 확인 창 대신 자동 판단이 들어가서 1–4, 7의 「확인 창만 뜬다」 구멍이 커진다(추측: deny는 그대로 적용된다고 알고 있다) | 4부(올리기)는 기본 모드로 켜서 한다 |
| 9 | 규칙 겹침 | — | allow `manage.py test *`처럼 `*`로 끝나는 규칙은, 셸이 명령을 이어 붙인 것을 Claude Code가 나눠서 검사하는지에 기댄다(추측) | CLAUDE.md 「실행 명령」에 「명령은 한 줄에 하나」를 이미 적었다 |

## 이미 고친 것 (내가 쓴 권한 파일의 실수)

- allow의 `git tag --list*`는 deny `git tag *`에 먼저 걸려 쓸모가 없었다. 태그 조회용으로 `git show-ref --tags*`로 바꿨다.
- local의 `kituv.py pip list` allow는 shared의 ask `*kituv.py*`에 먼저 걸려 쓸모가 없어서 뺐다(목록 보기도 확인 창이 뜬다).
