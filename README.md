# flipTURN Portfolio

따뜻함과 감각을 바탕으로 한 개인 포트폴리오 웹사이트

## 🎨 프로젝트 개요

**flipTURN Portfolio**는 유연한 전환(Flip)에서 단단한 결과(TURN)로의 철학을 담은 개인 포트폴리오 웹사이트입니다.

### 핵심 특징
- 🎨 알록달록한 플랫 디자인
- 📱 완전 반응형 웹사이트
- ⚡ 순수 HTML/CSS/JavaScript
- 🔥 Firebase 호스팅
- 💫 부드러운 애니메이션 효과

## 🛠️ 기술 스택

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Styling**: CSS Grid, Flexbox, CSS Variables
- **Animation**: CSS Animations, JavaScript Intersection Observer
- **Hosting**: Firebase Hosting
- **Fonts**: Pretendard, Poppins, Noto Sans KR, Inter

## 🎯 디자인 시스템

### 컬러 팔레트
- **배경색**: #FFF8F3 (크림톤)
- **포인트 컬러**: 
  - 코랄: #FFA6A6
  - 민트: #A8E6CF
  - 소프트블루: #AEDFF7
  - 딥코랄: #FF8A8A

### 타이포그래피
- **제목**: Pretendard Bold, Poppins SemiBold
- **본문**: Noto Sans KR Regular, Inter

## 📁 프로젝트 구조

```
portfolio1024/
├── index.html          # 메인 HTML 파일
├── styles.css          # CSS 스타일시트
├── script.js           # JavaScript 기능
├── firebase.json       # Firebase 설정
├── .firebaserc         # Firebase 프로젝트 설정
├── package.json        # 프로젝트 설정
└── README.md          # 프로젝트 문서
```

## 🚀 로컬 개발 환경 설정

### 1. 프로젝트 클론
```bash
git clone [repository-url]
cd portfolio1024
```

### 2. 로컬 서버 실행
```bash
# Python 3 사용
python -m http.server 8000

# 또는 Python 2 사용
python -m SimpleHTTPServer 8000

# 또는 Node.js 사용
npx serve .
```

### 3. 브라우저에서 확인
```
http://localhost:8000
```

## 🔥 Firebase 배포

### 1. Firebase CLI 설치
```bash
npm install -g firebase-tools
```

### 2. Firebase 로그인
```bash
firebase login
```

### 3. Firebase 프로젝트 초기화
```bash
firebase init hosting
```

### 4. 배포
```bash
firebase deploy
```

## 📱 반응형 디자인

- **Desktop**: 1200px 이상
- **Tablet**: 768px - 1199px
- **Mobile**: 767px 이하

## ✨ 주요 기능

### 네비게이션
- 스무스 스크롤
- 활성 섹션 하이라이트
- 모바일 햄버거 메뉴

### 애니메이션
- 스크롤 기반 애니메이션
- 호버 효과
- 패럴랙스 효과

### 폼 처리
- 연락처 폼 유효성 검사
- 실시간 알림 시스템

### 성능 최적화
- 이미지 지연 로딩
- CSS/JS 최적화
- 캐싱 전략

## 🎨 섹션 구성

1. **Intro**: 자기소개 및 메인 일러스트
2. **Projects**: 작업물 포트폴리오
3. **Skills**: 기술 스택 및 도구
4. **Experience**: 경력 타임라인
5. **flipTURN**: 브랜드 철학
6. **Blog**: 블로그 및 갤러리
7. **Contact**: 연락처 정보 및 폼

## 🔧 커스터마이징

### 컬러 변경
`styles.css`의 `:root` 섹션에서 CSS 변수를 수정하세요:

```css
:root {
  --bg-color: #FFF8F3;
  --coral: #FFA6A6;
  --mint: #A8E6CF;
  --soft-blue: #AEDFF7;
}
```

### 폰트 변경
HTML의 `<head>` 섹션에서 Google Fonts 링크를 수정하세요.

## 📄 라이선스

MIT License - 자유롭게 사용하실 수 있습니다.

## 📞 연락처

- **이름**: flipTURN
- **이메일**: danny229@naver.com
- **전화**: 010-3889-2259
- **Instagram**: [@younakimkim](https://www.instagram.com/younakimkim)

---

© 2025 flipTURN All Rights Reserved.
