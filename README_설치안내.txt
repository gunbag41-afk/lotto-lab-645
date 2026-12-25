LOTTO LAB 645 PLUS · Android 홈 화면 설치형 웹앱(PWA) v2.2

[실제 설치 방식]
이 ZIP의 파일들을 GitHub Pages 등 HTTPS 웹호스팅의 같은 디렉터리에 업로드하고 웹사이트를 엽니다.
Chrome(갤럭시) 메뉴 > '홈 화면에 추가' 또는 '앱 설치'를 선택합니다.
일반 HTML 파일(content://, file://)을 열면 앱 설치 기능과 Service Worker가 작동하지 않습니다.

[중요]
이 패키지는 Android APK가 아닙니다. Google Play 설치 인증도 구현하지 않았습니다.
기존에 설치된 Android 앱을 자동 교체하거나 기존 GitHub 사이트에 자동 배포하지 않습니다.
기존 안정판과 저장번호는 건드리지 않았습니다. 저장번호는 JSON 백업 후 새 주소에서 복원하세요.
로또 기본 데이터 1255회 유지. 최신 결과 자동 갱신은 기존 온라인 조회 기능과 서버 설정에 의존하며 보장하지 않습니다.
연금복권 비공식 수집 자료는 공식 당첨 결과와 대조해야 합니다.

[GitHub Pages 적용 예]
1. 테스트 저장소에 이 ZIP의 index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png를 모두 업로드
2. Settings > Pages > Deploy from a branch > main/(root) > Save
3. 배포된 https://.../ 사이트 주소를 Chrome에서 열고 메뉴 > 홈 화면에 추가
운영 사이트는 테스트 성공 및 사용자 승인 전 변경하지 마세요.
