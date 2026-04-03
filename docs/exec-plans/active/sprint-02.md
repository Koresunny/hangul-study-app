# Sprint 02 — 데이터 구조 개선

## 상태: 🔄 진행 중
## 시작일: 2024-04-03

---

## 목표
하드코딩 제거 및 JSON 데이터 분리

---

## 배경
Sprint 01에서 hangul.js 파일에
자음/모음 데이터가 하드코딩 되어있음
→ 데이터 수정 시 코드 직접 수정 필요
→ JSON 파일로 분리하여 관리 편의성 향상

---

## 작업 목록

### ⬜ 진행 예정
- [ ] data/ 폴더 생성
- [ ] data/config.json 생성 (앱 설정)
- [ ] data/jaeum.json 생성 (자음 데이터)
- [ ] data/moeum.json 생성 (모음 데이터)
- [ ] js/api.js 생성 (데이터 로드)
- [ ] js/app.js 수정 (API 사용)
- [ ] js/hangul.js 삭제
- [ ] index.html 수정 (ID 추가)
- [ ] service-worker.js 업데이트
- [ ] GitHub 배포
- [ ] 테스트 확인

---

## 새로운 파일 구조
