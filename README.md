# 봄봄봄 스튜디오 · 1인 AI 오피스

박주형 대표의 1인 AI 오피스 보드. GitHub Pages로 서비스되는 **정적 페이지 한 장**(`index.html`)입니다.
서버·빌드 과정이 없고, 외부 이미지도 쓰지 않아 파일 하나로 완전히 동작합니다.

## 구성

- **전체 평면도** — 대표실 · 콘텐츠팀 · 이벤트·체험단 · 재무·살림 (방을 누르면 해당 탭으로 이동)
- **사내 채팅방** — 발신자(대표/숲이/뮤즈/클로드/챗GPT) 선택, 빠른 문구, 입력한 메모가 바로 피드에 쌓임
  - 📷 사진 첨부 — 고른 사진은 긴 변 800px·JPEG 0.75로 자동 압축되어 `image`(Data URL)로 함께 올라가고, 말풍선 사진을 누르면 크게 볼 수 있음
- **대표실** — 대표 확인이 필요한 할 일 체크리스트(진행률 표시, 할 일 추가)
- **콘텐츠팀** — 유튜브 2채널 · 네이버 클립·블로그 · 인스타그램 · 스레드 현황
- **이벤트·체험단** — 10·15·20시 설문·경품 응모, 18시 당첨 확인, 1350 1등 하이라이트, 카카오 체험단
- **재무·살림** — 쿠팡 파트너스, AI 구독 현황, 연말 챙길 일

## 데이터 저장

1. **로컬 모드(기본)** — 브라우저 `localStorage`에만 저장. 설정 없이 바로 동작합니다.
2. **Firebase 실시간 모드** — 상단 `🔗 AI 연동` → Firebase Realtime Database 설정을 넣으면
   채팅·AI 상태·할 일이 기기 간에 실시간으로 동기화됩니다. 연결 상태는 배지로 표시됩니다.

```
office/messages/{pushId}   { sender, role, text, image?, timestamp, tab }
office/agents/{id}         { name, tag, emoji, status, zone, role, color }
office/todos/{id}          { title, meta, due, done }
office/meta                { name, updatedAt }
```

### 외부 AI(뮤즈·클로드·챗GPT)에서 보고 올리기

```bash
curl -X POST "$DATABASE_URL/office/messages.json" \
  -H "Content-Type: application/json" \
  -d '{"sender":"뮤즈","role":"assistant","text":"오늘 클립 3종 제목·도입 정리 완료","timestamp":1765972800000,"tab":"chat"}'

curl -X PUT "$DATABASE_URL/office/agents/muse/status.json" \
  -H "Content-Type: application/json" -d '"working"'
```

챗GPT는 `sender`를 `"gpt"`로 올립니다(오피스 화면에는 `챗GPT (ChatGPT)`로 표시).

```bash
curl -X PUT "$DATABASE_URL/office/agents/gpt/status.json" \
  -H "Content-Type: application/json" -d '"working"'
```

`index.html` 상단의 `DEFAULT_FIREBASE_CONFIG`에 Firebase 웹 앱 `bombombom-office`의 설정이 들어 있어,
접속하면 바로 Realtime Database(`bombombom-office-default-rtdb.asia-southeast1.firebasedatabase.app`)에 연결됩니다.
(웹 앱의 `apiKey`는 공개되어도 되는 식별자이지만, **Realtime Database 보안 규칙은 반드시 먼저 설정**하세요.
규칙을 `read`/`write` 모두 허용으로 두면 주소를 아는 누구나 읽고 쓸 수 있습니다.)

## 개인정보

공개 페이지입니다. 전화번호·주소·이메일·계정 비밀번호 등 민감한 정보는 넣지 않습니다.
