오늘 뭐 먹지 V3.0 설치
1. GitHub 기존 저장소 루트에 index.html, app.js, sw.js, manifest.json, icon-192.png, icon-512.png 업로드. worker 폴더는 GitHub Pages에 올릴 필요 없음. 기존 recipes.js는 삭제 가능.
2. Cloudflare Dashboard > Workers & Pages > Create Worker에서 Worker 생성. Edit code에서 worker/worker.js 전체 붙여넣고 Deploy.
3. Worker Settings > Variables and Secrets에 OPENAI_API_KEY를 Secret으로 추가. https://platform.openai.com/api-keys 에서 발급. API 결제 별도. ALLOWED_ORIGIN 변수에는 GitHub Pages 주소의 origin만 입력 (예: https://username.github.io, 저장소 경로 및 끝 슬래시 제외). OPENAI_MODEL 선택 변수 기본 gpt-4.1-mini. 저장 후 배포.
4. 앱을 새로고침하고 AI 서버 연결 설정에 Worker HTTPS 주소를 저장. 재료 선택 후 추천.
주의: CORS는 인증이 아님. 공개 Worker는 직접 호출될 수 있으므로 개인 테스트용으로만 사용하고 API 사용량 모니터링, 서버측 인증 및 요청 제한을 적용하기 전 공개 배포 금지. API 키는 GitHub에 올리지 말 것. AI 추천은 인터넷 필요. 생성 레시피는 실조리 검증되지 않음. 기존 앱 캐시가 남으면 앱 종료 후 재접속.
