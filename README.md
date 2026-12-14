# API Pulse

브라우저 기반 HTTP 요청 및 응답 분석 도구. API 연동 과정에서 메서드, 요청 헤더/본문, 응답 상태·시간·크기 등을 점검하기 위한 미니 프로젝트입니다.

## 실행 / 배포
- `index.html`, `style.css`, `app.js`, `README.md`를 같은 폴더에 두고 `index.html`을 엽니다.
- GitHub 저장소 `api-pulse`를 Public으로 생성하고 네 파일을 저장소 루트에 업로드합니다.
- Settings → Pages → Deploy from a branch → main → / (root) → Save.

## 기능
- GET, POST, PUT, PATCH, DELETE, HEAD; JSON 헤더, 텍스트/JSON 본문.
- Fetch API 기반 실제 HTTP 요청, AbortController 기반 요청 취소 및 타임아웃.
- 상태 코드, 본문 수신까지 경과 시간, 디코딩된 본문의 UTF-8 크기, 접근 가능한 헤더 표시.
- JSON 응답 정렬, 응답 복사 및 다운로드.
- 별도 네트워크가 필요 없는 로컬 시뮬레이션(기본값). 가상 응답은 실제 서버의 동작을 보장하지 않습니다. `/404` 경로의 GET으로 오류 응답을 확인할 수 있습니다.

## 제한
실제 HTTP 요청은 브라우저의 CORS, 혼합 콘텐츠, 금지 헤더 정책에 따릅니다. 프록시 서버는 포함하지 않습니다. 크기는 실제 전송량과 다를 수 있습니다. 입력을 영구 저장하지 않으며 실제 모드에서는 입력한 요청이 대상 서버로 전송됩니다. 비밀 키를 공유하지 마세요. 예제 URL은 외부 서비스에 의존하므로 가용성이 보장되지 않습니다. 복사는 브라우저 권한에 따라 제한될 수 있습니다.

## 기술
HTML, CSS, JavaScript, Fetch API, Headers, AbortController, TextEncoder, Blob API. 별도 설치 없이 사용 가능.
