# pd-skill-check

제작팀 역량·업무범위 진단 2026 — 개인 링크 화면 (깃허브 페이지).

- 화면: 이 저장소의 `index.html` (깃허브 페이지로 공개)
- 저장: 구글 앱스 스크립트 웹 앱 → 구글 시트 "제작팀 역량 진단 2026"
- 사람마다 `https://<아이디>.github.io/pd-skill-check/?k=<개인키>` 링크 하나. 키는 시트 "사람" 탭에서 만들어지고, 이름·문항은 앱스 스크립트(`Code.gs`)에만 있습니다. **`Code.gs`는 이 저장소에 올리지 마세요** (구성원 이름이 들어 있음).

## 처음 설정

1. script.google.com → 새 프로젝트 → `Code.gs` 붙여 넣기 → `setup` 실행
2. 배포 → 새 배포 → 웹 앱 (실행: 나 / 액세스: 모든 사용자) → `…/exec` 주소 복사
3. 이 저장소 `index.html` 위쪽 `var EXEC_URL = '';` 따옴표 안에 2번 주소를 넣고 커밋
4. Settings → Pages → Branch: `main` / `(root)` → Save (무료 계정은 저장소가 Public이어야 함)
5. `Code.gs` 맨 위 `PAGE_URL`에 페이지 주소를 넣고 저장 → `makeLinks` 실행 → "사람" 탭의 링크·보낼 문구를 각자에게 전달

## 수정할 때

- 화면(`index.html`): 커밋하면 1~2분 뒤 반영
- 문항·사람·마감(`Code.gs`): 앱스 스크립트에서 고친 뒤 배포 관리 → 수정 → 새 버전 (EXEC_URL은 그대로)
