# I ♥ 東京 — 여행 앱

도쿄 3박 4일(2027.02.13–02.16) 일정 앱. 홈 화면에 추가해서 쓰는 웹앱(PWA)이고, 한 번 열면 인터넷 없이도 열려.

## 파일
- `index.html` — 앱 화면
- `data.js` — 일정·장소·체크·짐·링크·경비 데이터 (노션 기준). 내용 바꿀 땐 이 파일만 고치면 돼
- `sw.js` — 오프라인 저장. 데이터 바꾸면 맨 위 `VERSION` 숫자 올리기 (tk-v1 → tk-v2)
- `manifest.webmanifest`, `icons/` — 홈 화면 아이콘
- `fonts/` — Pretendard
- `api/data.js` — 앱에서 고친 내용을 모든 기기에 동기화 (Vercel Storage)

## 배포 (GitHub → Vercel)
1. github.com → 오른쪽 위 ＋ → New repository → 이름 `tokyo` → Create
2. "uploading an existing file" 누르고 이 폴더 안의 파일·폴더를 전부 끌어다 놓기 → Commit changes
3. vercel.com → Add New → Project → `tokyo` Import → Framework Preset: Other → Deploy
4. Vercel 프로젝트 → Storage → Create Database → Upstash(Redis) → 프로젝트에 Connect → Redeploy
5. 나온 주소(…vercel.app)를 아이폰 사파리로 열기 → 공유 → 홈 화면에 추가

## 수정 방식
- 수정은 노션에서 하고, "앱 맞춰줘" 하면 `data.js`에 반영 (`TRIP_REV` 올림)
- 앱 오른쪽 위 ✏️ 편집으로도 고칠 수 있음 (모든 기기 동기화)
- 경비 통화는 KRW 또는 JPY (1엔 ≈ 8.5원으로 환산, index.html의 `RATE`)
