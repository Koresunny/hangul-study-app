# AGENTS.md
# 한글 공부 앱 — 역할 및 진행 가이드

## 프로젝트 개요
- 목적: 4살 아이가 즐겁게 한글 자음/모음을 배울 수 있는 PWA 앱
- 타겟: 4세 유아
- 플랫폼: PC 브라우저 + 모바일/태블릿 (PWA)
- 저장소: https://github.com/Koresunny/hangul-study-app
- 배포: https://koresunny.github.io/hangul-study-app/

---

## 다시 시작하는 방법 🚀

### STEP 1. 저장소 Clone
git clone https://github.com/Koresunny/hangul-study-app.git
cd hangul-study-app

### STEP 2. VS Code 열기
code .

### STEP 3. Live Server 실행
index.html 우클릭
→ Open with Live Server

### STEP 4. 현재 진행 Sprint 확인
docs/exec-plans/active/ 폴더에서
현재 진행 중인 Sprint 확인 후 작업!

### STEP 5. 배포
git add .
git commit -m "✨ 작업 내용"
git push origin main

---

## 현재 진행 상황

### ✅ 완료
- Sprint 01: MVP 구현 및 배포

### 🔄 진행 중
- Sprint 02: 데이터 구조 개선 (JSON 분리)

### ⬜ 예정
- Sprint 03: 퀴즈 레벨 시스템
- Sprint 04: 학습 진도 저장
- Sprint 05: 받침 학습

---

## 역할 정의

### 👨‍💻 개발자 (Koresunny)
- 기능 요구사항 정의
- 콘텐츠 검토 및 승인
- 테스트 및 피드백

### 🤖 AI (Claude)
- 문서 작성
- 코드 작성 및 리뷰
- 설계 제안 및 논의

### 👶 최종 사용자
- 4살 조카
- 한글 자음/모음 학습

### 👨‍👩‍👧 보호자
- 앱 설치 및 실행
- 학습 진도 확인

---

## 커밋 메시지 규칙
- 🎉 첫 번째 커밋
- ✨ 기능 추가
- 🐛 버그 수정
- 💄 디자인 수정
- 📝 문서 수정
- ♻️ 코드 리팩토링
- 🔧 설정 변경
- 🔊 소리 관련
- 💕 사진/이미지 관련

---

## 문서 구조
docs/
├── design-docs/
├── exec-plans/
│   ├── active/
│   │   └── sprint-02.md   ← 현재 진행 중
│   ├── completed/
│   │   └── sprint-01.md   ← 완료
│   └── tech-debt-tracker.md
└── product-specs/
    └── MVP.md