# AI Card Battle 🎴⚔️

AI 기반 캐릭터 생성 및 전투 카드 배틀 게임

<img src="https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white" /> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black" /> <img src="https://img.shields.io/badge/Claude_API-181818?style=flat" />

## 🎮 게임 소개

Claude AI를 활용한 동적 캐릭터 및 스킬 생성 시스템이 특징인 턴제 카드 배틀 게임입니다. 
플레이어는 독특한 캐릭터를 생성하고, AI가 만든 스킬을 장착하여 다른 플레이어나 AI와 전투할 수 있습니다.

### ✨ 주요 기능

- **🤖 AI 기반 콘텐츠 생성**
  - Claude API를 통한 캐릭터 자동 생성 (이름, 직업, 스토리, 스탯)
  - 프롬프트 기반 커스텀 스킬 생성
  - 맥락 인식 AI 로어(lore) 작성

- **⚔️ 전략적 전투 시스템**
  - 6개 스킬 슬롯 기반 전투
  - 4가지 스킬 속성 (물리, 정신, 원소, 버프)
  - 종족 간 상성 시스템
  - 상태 효과 (화상, 빙결, 독, 기절 등)

- **🎨 캐릭터 커스터마이징**
  - 9개 원소 속성 (불, 얼음, 자연, 어둠, 빛, 번개, 바람, 대지, 독)
  - 커스텀 종족 생성
  - 이미지 및 스토리 편집

- **💾 로컬 스토리지**
  - 브라우저 로컬스토리지를 통한 데이터 저장
  - 캐릭터 가져오기/내보내기 (JSON)

## 🚀 시작하기

### 필요 사항

- 모던 웹 브라우저 (Chrome, Firefox, Safari, Edge)
- Anthropic Claude API 키 (**필수**)

### 설치 및 실행

1. **파일 다운로드**
   ```bash
   git clone https://github.com/yourusername/ai-card-battle.git
   cd ai-card-battle
   ```

2. **브라우저에서 열기**
   - `index.html` 파일을 더블클릭하거나
   - 브라우저에 드래그 앤 드롭

3. **API 키 설정**
   - 설정 탭에서 Anthropic API 키 입력
   - [여기서 발급받기](https://console.anthropic.com/)

## 📖 사용 방법

### 1️⃣ 캐릭터 생성

**랜덤 생성:**
- 캐릭터 탭 → "랜덤 캐릭터" 버튼
- AI가 완전 자동으로 캐릭터 생성

**수동 생성:**
- 이름, 직업, 원소, 종족 선택
- 프롬프트 입력으로 AI가 상세 설정 생성

### 2️⃣ 스킬 관리

- 스킬 탭에서 캐릭터 선택
- "새 스킬 생성" → 컨셉 입력 → AI가 스킬 생성
- 최대 6개 스킬 장착 가능

### 3️⃣ 전투

- 아레나 탭 → 내 캐릭터 선택
- 상대 선택 (AI 적 or 다른 캐릭터)
- 턴제 전투 시작
  - MP 소모하여 스킬 사용
  - 적 HP 0 만들기

## 🎯 전투 시스템

### 스킬 속성

| 속성 | 아이콘 | 특징 |
|------|--------|------|
| **물리** | ⚔️ | 기본 공격력 기반 |
| **정신** | 🧠 | 정신력 기반 (특정 종족 약점) |
| **원소** | 🌀 | 속성 상성 시스템 |
| **버프** | 🛡️ | 아군 강화/적 약화 |

### 상태 효과

- 🔥 **화상**: 턴마다 지속 피해
- ❄️ **빙결**: 스킬 사용 불가
- 🟢 **독**: 중첩 가능한 지속 피해
- 💫 **기절**: 1턴 행동 불가
- ⬆️ **공격력 증가**: ATK 30% 증가
- 🛡️ **보호막**: DEF 50% 증가

## 🔧 기술 스택

- **Frontend**: HTML5, CSS3 (Grid/Flexbox), Vanilla JavaScript
- **AI**: Anthropic Claude API (Sonnet 4)
- **Storage**: LocalStorage API
- **Fonts**: Google Fonts (Cinzel, Noto Sans KR, JetBrains Mono)

## 📂 프로젝트 구조

```
ai-card-battle/
│
├── index.html          # 단일 파일 애플리케이션
│
└── README.md           # 본 문서
```

> 💡 **노트**: 이 게임은 단일 HTML 파일로 구성되어 있어 별도의 빌드 과정이 필요 없습니다.

## 🎨 UI/UX 특징

- **다크 테마**: 판타지 게임 느낌의 다크 골드 컬러 스킴
- **반응형 디자인**: 모바일/태블릿/데스크톱 지원
- **부드러운 애니메이션**: CSS transition 기반 인터랙션
- **직관적 탭 내비게이션**: 캐릭터/스킬/로어/아레나/설정

## ⚠️ 주의사항

- API 키는 브라우저 로컬스토리지에 저장됩니다 (보안에 유의)
- API 사용량에 따라 요금이 발생할 수 있습니다
- 브라우저 캐시 삭제 시 데이터 손실 가능 (JSON 백업 권장)

## 🔮 향후 계획

- [ ] 멀티플레이어 대전 (WebSocket)
- [ ] 캐릭터 이미지 AI 생성
- [ ] 덱 빌딩 시스템
- [ ] 리그 및 순위표
- [ ] 모바일 앱 버전

## 🤝 기여

이슈 및 풀 리퀘스트 환영합니다!

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📜 라이선스

이 프로젝트는 MIT 라이선스 하에 있습니다. 자유롭게 사용하세요.

## 👨‍💻 개발자

제작: Your Name

## 🙏 감사의 말

- [Anthropic](https://www.anthropic.com) - Claude API 제공
- [Google Fonts](https://fonts.google.com) - 폰트 제공

---

<div align="center">

**즐거운 게임 되세요! ⚔️🎴**

Made with ❤️ and 🤖

</div>
