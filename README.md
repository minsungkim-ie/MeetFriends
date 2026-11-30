# 친구 약속 잡기 (로그인 없이 쓰는 버전)

## 1. Firebase 프로젝트 만들기 (무료)
1. https://console.firebase.google.com 접속 → 프로젝트 추가 (애널리틱스는 꺼도 됨)
2. 왼쪽 메뉴 **빌드 → Realtime Database → 데이터베이스 만들기**
   - 위치: 싱가포르(asia-southeast1) 추천, 보안 규칙은 "테스트 모드"로 시작해도 됨
3. 같은 화면의 **규칙** 탭에 `database.rules.json` 내용을 붙여넣고 **게시**
4. **프로젝트 설정(톱니바퀴) → 일반 → 내 앱 → 웹 앱(</>) 추가**
   - 나오는 `firebaseConfig` 값(apiKey, authDomain, databaseURL, projectId, appId)을 복사

## 2. index.html에 설정값 넣기
`index.html` 위쪽의 `FIREBASE_CONFIG` 안 `YOUR_...` 부분을 위에서 복사한 값으로 바꿉니다.

## 3. 웹에 올리기 (둘 중 하나)
- **Netlify Drop**: https://app.netlify.com/drop 에 이 폴더(또는 index.html)를 끌어다 놓기 → 링크 생성
- **GitHub Pages**: 새 저장소에 index.html 업로드 → Settings → Pages → main 브랜치 선택

## 4. 친구들에게 링크 전달
로그인 없이 링크만 열면 이름 선택 → 입력 → 전체 현황 확인이 됩니다.

## 참고
- apiKey는 웹앱에서 공개되는 값이라 괜찮지만, 규칙(database.rules.json)은 꼭 적용하세요.
  규칙은 `avail/p0~p8` 칸에만 쓰기를 허용합니다.
- 누구나 링크가 있으면 읽고 쓸 수 있어요. 링크는 친구들끼리만 공유하세요.
- 데이터가 필요 없어지면 Firebase 콘솔에서 Realtime Database 데이터를 삭제하면 됩니다.
