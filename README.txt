우리집 가계부 PWA 배포 안내

이 패키지는 기존 Google Apps Script 가계부를 표시하는 설치용 웹앱 껍데기입니다.
기존 Code.gs / WebApp.gs / Index.html 및 Google Sheets 데이터는 수정하지 않습니다.
서비스 워커는 설치 화면만 캐시합니다. 가계부 자체와 데이터는 오프라인에서 작동하지 않습니다.

[GitHub Pages 배포]
1. GitHub에서 새 저장소를 만듭니다. 예: household-budget-pwa
2. ZIP 압축을 풀고 index.html, manifest.json, service-worker.js, icons 폴더를 저장소 최상위에 올립니다.
3. 저장소 Settings > Pages로 이동합니다.
4. Deploy from a branch 선택, Branch는 main, Folder는 /(root)로 지정하고 Save를 누릅니다.
5. 공개된 https://GitHub계정명.github.io/저장소이름/ 주소로 접속합니다.

[아이폰]
Safari에서 위 주소 접속 > 공유 버튼 > 홈 화면에 추가 > 추가.
[안드로이드]
Chrome에서 위 주소 접속 > 메뉴(⋮) > 앱 설치 또는 홈 화면에 추가.

중요한 제한
이 화면은 Apps Script 웹앱을 iframe으로 표시합니다. Google 측에서 외부 iframe 표시를 차단하면 화면이 비어 보일 수 있습니다.
그 경우 상단의 '새 창에서 열기'를 누르면 기존 가계부가 열립니다. iframe 표시를 확실히 허용하려면 Apps Script의 doGet 응답에 XFrameOptionsMode.ALLOWALL 설정이 필요할 수 있습니다. 이는 기존 WebApp.gs의 doGet 구성을 확인한 뒤 적용해야 하며, Code.gs는 수정할 필요가 없습니다.

두 기기에서 동일한 Google Sheets를 사용하려면 두 기기 모두 권한이 있는 동일한 Google 계정으로 로그인해야 합니다.
