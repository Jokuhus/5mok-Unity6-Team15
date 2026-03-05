# ⚪⚫ 5mok-Unity6-Team15
> **Unity 6를 활용한 온라인/AI 오목 대전 프로젝트**
> 
> 팀 프로젝트 기간: 2026.02.12 ~ 2026.03.2 (약 3주)

---

## 📝 프로젝트 소개
이 프로젝트는 Unity 6를 활용하여 제작된 오목 게임입니다.  
기본적인 대전 로직부터 AI 모드, 그리고 깔끔한 UI/UX를 제공하는 것을 목표로 하였습니다.

---

## 🛠 기술 스택 (Tech Stack)
- **Engine:** Unity 6
- **Language:** C#
- **Version Control:** Git (GitHub)
- **Key Modules:**
  - `Unity UI (UGUI)`
  - `Singleton Pattern` (매니저 클래스 관리)
  - `Minimax Algorithm` (AI 대전 로직 - 해당 시)

---

## 📂 브랜치
모든 기능은 Feature Branch 전략을 사용하여 독립적으로 개발되었습니다.  
GameManager(게임 로직), Login(인증), OmokAI(알고리즘) 등 각 모듈별 개발 완료 후 main 브랜치에 머지 및 정리(Cleanup)를 완료하였습니다.  
자세한 개발 로그는 [Commits] 탭에서 확인하실 수 있습니다.

---

## ⭐ 나의 기여도 (My Contributions)
> **이 프로젝트에서 제가 담당한 주요 기능들입니다.**

### 1️⃣ 게임 관리 시스템 (GameManager)
- 오목의 승리 조건(5목 체크) 및 금수 검사 알고리즘 구현
- 상태 패턴을 활용한 턴제 시스템 및 플래그를 통한 게임 오버 상태 처리 로직 설계
- 싱글톤 패턴을 활용하여 전역에서 접근 가능한 데이터 구조 구축

### 2️⃣ UI
- 인게임 UI 제작

---

## 📺 실행 화면 (Screenshots/GIF)
| 메인 화면 | 게임 플레이 | 결과 팝업 |
| :---: | :---: | :---: |
| <img src="https://github.com/user-attachments/assets/4d84a210-b88a-4b29-ad26-d1753a3c5c25" width="250" /> | <img src="https://github.com/user-attachments/assets/ae10621a-4fb3-413f-a958-8c70d450439b" width="250" /> | <img src="https://github.com/user-attachments/assets/2ca2c061-ef59-4950-b2c9-871fe3730d4b" width="250" /> |

---

## 🚀 문제 해결 및 경험 (Troubleshooting)
- **문제:** 금수 검사시 놓치는 예외사항 발견
- **해결:** 오픈소스 오목 엔진을 참고하여 필요에 맞게 알고리즘을 변형한 후 적용
- **배운 점:** 모든 상황에 나만의 알고리즘을 만들기 보다 이미 연구된 알고리즘을 적절히 활용하는 것이 중요
<br>

- **문제:** 게임 종료시 승패 팝업이 즉시 뜨며 보드를 가려서 4목을 놓치면 왜 졌는지도 모름
- **해결:** 승패 팝업에 보드 보기 버튼을 추가 해 보드 상황을 다시 볼 수 있도록 함
- **배운 점:** QA를 통해 유저

---
