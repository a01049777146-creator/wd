# Tetris Game

클래식 테트리스 게임입니다.

## 기능

- 🎮 Hold 기능 (Shift 키)
- 👀 다음 블록 3개 미리보기
- 👻 고스트 블록 (착지 위치 표시)
- ⚡ 속도 조절 (S 키로 1x/2x/4x/6x 전환)
- 📊 점수 및 라인 카운터

## 조작법

- `← / →`: 좌우 이동
- `↓`: 소프트 드롭 (빠른 낙하)
- `↑`: 회전
- `Space`: 하드 드롭 (즉시 착지)
- `Shift`: Hold (블록 저장/교체)
- `S`: 속도 토글 (x1, x2, x4, x6)

## Vercel 배포 방법

### 방법 1: Vercel CLI 사용

1. Vercel CLI 설치:
\`\`\`bash
npm i -g vercel
\`\`\`

2. 프로젝트 디렉토리에서 배포:
\`\`\`bash
vercel
\`\`\`

3. 프로덕션 배포:
\`\`\`bash
vercel --prod
\`\`\`

### 방법 2: Vercel 웹사이트 사용

1. [vercel.com](https://vercel.com) 접속 및 로그인
2. "Add New..." → "Project" 클릭
3. GitHub 저장소 연결 또는 "Import from Git" 선택
4. 프로젝트 디렉토리 선택
5. "Deploy" 클릭

### 방법 3: GitHub 연동 자동 배포

1. 이 프로젝트를 GitHub 저장소에 푸시
2. Vercel에서 GitHub 저장소 연결
3. 자동으로 배포되며, 이후 푸시할 때마다 자동 배포

## 로컬 실행

브라우저에서 `index.html` 파일을 직접 열거나:

\`\`\`bash
npx serve .
\`\`\`

또는 Python이 설치되어 있다면:

\`\`\`bash
python -m http.server 3000
\`\`\`

그 후 `http://localhost:3000`에서 접속하세요.

## 기술 스택

- HTML5 Canvas
- Vanilla JavaScript
- CSS3

## 라이선스

MIT

