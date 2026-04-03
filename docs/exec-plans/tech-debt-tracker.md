# 기술 부채 트래커

## 업데이트: 2024-04-03
## 저장소: https://github.com/Koresunny/hangul-study-app

---

## 🔴 높은 우선순위

| ID | 내용 | 발견일 | 상태 | Sprint |
|----|------|--------|------|--------|
| TD-001 | 데이터 하드코딩 (hangul.js) | 2024-04-03 | 🔄 진행 중 | Sprint-02 |
| TD-002 | 모바일 소리 자동재생 제한 | 2024-04-03 | ✅ 해결 | Sprint-01 |
| TD-003 | GitHub Pages 404 에러 | 2024-04-03 | ✅ 해결 | Sprint-01 |

---

## 🟡 중간 우선순위

| ID | 내용 | 발견일 | 상태 | Sprint |
|----|------|--------|------|--------|
| TD-004 | PWA 오프라인 캐시 최적화 | 2024-04-03 | ⬜ 예정 | Sprint-03 |
| TD-005 | 퀴즈 레벨 시스템 없음 | 2024-04-03 | ⬜ 예정 | Sprint-03 |
| TD-006 | echo $null 빈 파일 생성 문제 | 2024-04-03 | ✅ 해결 | Sprint-01 |

---

## 🟢 낮은 우선순위

| ID | 내용 | 발견일 | 상태 | Sprint |
|----|------|--------|------|--------|
| TD-007 | 받침 학습 기능 없음 | 2024-04-03 | ⬜ 예정 | Sprint-05 |
| TD-008 | 학습 진도 저장 없음 | 2024-04-03 | ⬜ 예정 | Sprint-04 |
| TD-009 | 보호자 설정 화면 없음 | 2024-04-03 | ⬜ 예정 | Sprint-05 |
| TD-010 | 단어 학습 기능 없음 | 2024-04-03 | ⬜ 예정 | Sprint-05 |

---

## 해결된 이슈 상세

### ✅ TD-002 모바일 소리 문제
- 원인: 모바일 브라우저 자동 소리 재생 차단
- 해결:
```javascript
// touchstart/click 이벤트로 오디오 활성화
document.addEventListener('touchstart', unlockAudio, { once: true });
document.addEventListener('click', unlockAudio, { once: true });