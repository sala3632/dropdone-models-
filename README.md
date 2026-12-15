# dropdone-models

Drop & Done 앱의 폰 안(온디바이스) AI 악기 나누기 엔진 파일 보관소입니다.
AI engine files for on-device source separation in the Drop & Done app.

- `v2/` — gzip으로 압축하고 20MB 미만 조각으로 나눈 파일 (앱이 받아서 합치고 풀어 SHA-256으로 확인)
- `v2/manifest.json` — 원본 크기 · SHA-256 · 조각 목록
- 라이선스와 출처: [NOTICE.md](NOTICE.md)

파일을 바꾸지 마세요. 앱이 원본 SHA-256과 다르면 쓰지 않습니다.
