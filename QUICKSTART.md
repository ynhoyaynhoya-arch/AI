# 빠른 시작 가이드 🚀

## 1. 저장소 설정

### GitHub에 업로드하기

```bash
# 1. 로컬에 저장소 생성
git init

# 2. 파일 추가
git add .

# 3. 첫 커밋
git commit -m "Initial commit: AI Card Battle v3"

# 4. GitHub 저장소 연결
git remote add origin https://github.com/yourusername/ai-card-battle.git

# 5. 푸시
git branch -M main
git push -u origin main
```

## 2. GitHub Pages로 배포 (선택)

1. GitHub 저장소 → Settings
2. 왼쪽 메뉴 → Pages
3. Source: `main` branch 선택
4. Save 클릭
5. 몇 분 후 `https://yourusername.github.io/ai-card-battle/` 에서 접속 가능!

## 3. API 키 발급받기

1. https://console.anthropic.com/ 방문
2. 회원가입/로그인
3. API Keys 메뉴에서 새 키 생성
4. 게임 내 설정 탭에서 입력

## 4. 첫 캐릭터 만들기

1. 캐릭터 탭 이동
2. "랜덤 캐릭터" 버튼 클릭
3. AI가 자동으로 캐릭터 생성!
4. 스킬 탭에서 스킬 추가
5. 아레나에서 전투 시작!

---

## 📝 Git 커밋 메시지 컨벤션

```
feat: 새로운 기능 추가
fix: 버그 수정
docs: 문서 수정
style: 코드 포맷팅
refactor: 코드 리팩토링
perf: 성능 개선
test: 테스트 추가
chore: 빌드 설정 등
```

예시:
```bash
git commit -m "feat: 종족 상성 시스템 추가"
git commit -m "fix: 스킬 쿨다운 버그 수정"
```

## 🔍 프로젝트 디렉토리 구조

```
ai-card-battle/
├── index.html           # 메인 게임 파일
├── README.md            # 프로젝트 설명
├── LICENSE              # MIT 라이선스
├── .gitignore           # Git 제외 파일 목록
└── QUICKSTART.md        # 이 파일
```

## 💡 팁

- **백업**: 중요한 캐릭터는 JSON으로 내보내기
- **API 비용**: Claude API는 유료이므로 사용량 확인
- **로컬 테스트**: 먼저 로컬에서 충분히 테스트 후 배포
- **버전 관리**: 주요 변경사항마다 커밋

---

**Happy Coding! ⚔️🎮**
