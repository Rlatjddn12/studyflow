# StudyFlow

> **AI가 공부 계획을 짜 주고, 공부 타이머·할 일 체크·학습 유형 분석·공유 카드까지 이어지는 학생용 공부 관리 웹앱.**

- **만든 때:** 2026년 4월 7일 ~ 5월 7일
- **스택:** React 19, Vite, Supabase(로그인·DB), Claude API(`api/generate.js` 서버리스 함수로 계획 생성), PWA
- **실행:**
  1. `.env`에 `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` 넣기 (서버 함수에는 `ANTHROPIC_API_KEY`)
  2. `npm install` → `npm run dev`

## 구조
- `src/App.jsx` — 온보딩, 플랜 생성, 오늘의 세션·타이머, 학습 유형(완벽주의 학습러 / 꾸준한 실천가 / 성장 중인 도전자), 공유 카드
- `src/lib/supabase.js` — Supabase 클라이언트
- `api/generate.js` — Claude API로 공부 계획을 만드는 서버리스 함수 (키는 환경 변수로만)
