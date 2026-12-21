# 📝 Git·GitHub 기초 및 버전 관리 (2026.12.21)

## 1. 버전 관리와 Git·GitHub
- **버전 관리**: 파일이 바뀌어 온 과정을 시점별로 기록해 두고, 언제든 원하는 시점으로 돌아갈 수 있게 하는 것
  - `보고서_최종_진짜최종(1).docx` 같은 파일이 쌓이는 문제를 막아 줌
- **Git** 📷: 버전 관리 프로그램 = 휴대폰 **카메라**
  - 내 컴퓨터에 설치, 인터넷 없이도 동작, 무료
  - 2005년 리누스 토르발스(리눅스 개발자)가 만듦
- **GitHub** ☁️: Git 기록을 인터넷에 올려 공유·협업하는 웹사이트 = **클라우드 앨범**
- **AI 개발자에게 필요한 이유**: 실험 기록·되돌리기, 최신 AI 코드가 GitHub에 모여 있음, 팀 협업, GitHub 주소 = **포트폴리오이자 이력서**

## 2. 개발 환경 준비
- **설치**: Git(Windows 설치 파일 / macOS `brew install git`), GitHub 가입 + **2단계 인증(2FA)**, VS Code
- **VS Code**: 코드 작성, 파일 관리, 터미널, Git, Markdown 미리보기를 한 화면에서
- **Markdown(.md)**: `#`(제목), `-`(목록), `**`(굵게) 같은 기호로 글을 꾸미는 형식. GitHub 첫 화면인 `README.md`도 Markdown
- **터미널**: 마우스 대신 글자로 명령하는 창. VS Code에서 `Ctrl + 백틱(`)`, 기본 프로필은 **Git Bash**

| 명령어 | 의미 |
|---|---|
| `pwd` | 현재 위치 확인 |
| `ls` / `ls -a` / `ls -al` | 폴더 내용 보기 / 숨김 파일 포함 / 자세히 |
| `cd 폴더` / `cd ..` / `cd ~` | 이동 / 상위 폴더 / 홈 폴더 |
| `mkdir 폴더` | 폴더 만들기 |
| `code .` | 현재 폴더를 VS Code로 열기 |

- **터미널 Tip**: `↑` 이전 명령, `clear` 화면 정리, `Ctrl + C` 멈춤, `q` `(END)` 화면 나가기
  - ⚠️ 폴더 이름에 **한글·띄어쓰기 금지** → 영문 소문자와 `-` 사용
- **Git 초기 설정** (기록 남기는 사람 설정, 컴퓨터마다 한 번)
  ```bash
  git config --global user.name "이름"
  git config --global user.email "GitHub 가입 이메일"   # 다르면 GitHub 활동 기록이 안 채워짐
  git config --global init.defaultBranch main
  ```

## 3. 내 컴퓨터에서 Git 사용하기
- **저장소(Repository)**: Git이 변경 이력을 기록하는 폴더
  - `git init` → 숨김 폴더 `.git/` 생성 (모든 기록이 보관되는 앨범)

### Git의 3개 영역

![Git의 3개 영역](images/git-3-areas.png)

- **작업 폴더**: 과제를 작성·수정하는 책상
- **스테이징 영역**: 이번에 제출할 과제를 골라 놓는 공간
- **저장소**: 제출한 과제와 이력을 보관하는 공간
- 파일을 고치기만 해서는 기록이 남지 않음 → `add`로 담고 `commit`으로 저장해야 함

### 기본 흐름
- `git status` → 상태 **수시로 확인**
- `git add 파일` → 스테이징 (`git add .`은 전체, 되도록 파일 지정 권장)
- `git commit -m "메시지"` → 기록
- **커밋**: 그 순간 저장소 전체의 스냅샷 (작성자·시간·메시지·고유 번호(해시) 포함)
- **이력 보기**: `git log --oneline`(커밋 목록), `git diff`(바뀐 내용), VS Code **Git Graph** 확장, 소스 제어 탭

### 좋은 커밋 습관
- "한 문장으로 설명할 수 있는 변경" 하나마다 커밋
- 메시지는 `유형: 내용` 형식으로 짧고 구체적으로
  - `feat`(기능), `fix`(오류 수정), `docs`(문서), `style`(서식), `refactor`(구조 개선), `test`(테스트), `chore`(설정 등)

## 4. 되돌리기와 .gitignore
| 하고 싶은 일 | 명령어 |
|---|---|
| 파일 수정 취소 | `git restore 파일` |
| add 취소 | `git restore --staged 파일` |
| 마지막 커밋 메시지 수정 | `git commit --amend -m "새 메시지"` |
| 마지막 커밋 취소 (변경 유지) | `git reset --soft HEAD~1` |
| 마지막 커밋 + 변경까지 삭제 | `git reset --hard HEAD~1` |
| 특정 커밋 취소 | `git revert 커밋번호` |

- **.gitignore**: Git이 무시할 파일 목록 → **프로젝트 시작할 때 가장 먼저 만들기**
  - 올리면 안 되는 것: 비밀번호·API 키·`.env`, 민감한 데이터, 대용량 데이터·모델 파일, `.DS_Store` 같은 자동 생성 파일
  - 작성 예: `test.md`(특정 파일), `*.csv`(같은 확장자 전체), `data/`(폴더 전체)
  - 이미 커밋한 파일은 `git rm --cached 파일`로 추적 제외 (과거 기록엔 남으므로 비밀 정보는 **처음부터 커밋 금지**)
  - 🎯 원칙: 코드·문서는 GitHub에, 데이터·모델은 `.gitignore`로 제외

## 5. GitHub 원격 저장소
- **로컬 저장소**(내 컴퓨터) ↔ **원격 저장소**(GitHub), **커밋 단위**로 주고받음
- **push**
  1. GitHub에서 새 저장소 생성 (README 등 체크 X)
  2. `git remote add origin 주소` (`origin` = 원격 주소의 별명)
  3. `git push origin main`
  4. 처음엔 브라우저 로그인 (비밀번호 창이 뜨면 PAT 토큰 발급)
### clone: GitHub 저장소를 내 컴퓨터로 가져오기
- push와 반대 방향으로, **GitHub에 있는 저장소를 내 컴퓨터로 통째로 복사**하는 명령
  - 파일만 복사되는 것이 아니라 **기록(`.git`)과 `origin` 연결까지** 함께 복사됨
  - 그래서 clone한 저장소는 `git init`, `git remote add` 없이 **바로 push 가능**
- 📷 비유: 클라우드 앨범을 새 휴대폰에 그대로 내려받는 것 (사진과 앨범 연결까지 그대로)
- **오늘 실습 흐름** (포트폴리오 저장소 만들기)
  1. 포트폴리오 템플릿 저장소 접속 → **Use this template** → **Create a new repository**
  2. 이름 `portfolio`, 공개 범위 `Public`으로 내 GitHub에 저장소 생성
  3. 내 저장소에서 **`<> Code` → HTTPS 주소 복사**
  4. 터미널에서 clone
     ```bash
     cd ~/sesac
     git clone 복사한주소
     cd portfolio
     ```
  5. `README.md` 수정 → add → commit → push
- ⚠️ clone은 반드시 `~/sesac`처럼 **저장소가 아닌 폴더**에서 하기
  - `git-practice` 같은 저장소 안에서 clone하면 **저장소 안에 저장소**가 생겨 기록이 꼬임

### fetch / pull: GitHub의 최신 내용을 내 컴퓨터에 맞추기
- GitHub와 내 컴퓨터에 같은 저장소가 두 개 있으므로, **한쪽만 바뀌면 둘이 달라짐**
  - 예: GitHub 웹에서 ✏️ 연필 아이콘으로 README를 고치고 커밋 → GitHub에만 새 커밋이 생김
- 이때 GitHub에만 있는 커밋을 내 컴퓨터로 내려받는 명령이 `fetch`와 `pull`

| 명령어 | 하는 일 | 내 파일이 바뀌나? |
|---|---|---|
| `git fetch origin main` | GitHub의 최신 커밋 **정보만** 가져와 확인 | ❌ 그대로 |
| `git pull origin main` | 최신 커밋을 가져와서 **내 파일에 바로 반영** | ✅ 바뀜 |

- 📬 비유: `fetch`는 "새 편지가 왔는지 우편함만 확인", `pull`은 "편지를 꺼내 책상 위에 펼쳐 놓기"

### ⚠️ push 전에는 꼭 pull 먼저!
- GitHub에 내가 아직 받지 않은 커밋이 있는 상태에서 push하면 **push가 거절됨**
  - Git 입장에서는 "GitHub에 네가 모르는 변경이 있는데 덮어쓰면 안 돼!"라는 뜻
- 그래서 습관처럼 이 순서를 지키기
  > **pull → 작업 시작 → … → pull → push**
- 충돌 해결 방법은 나중에 「협업 및 버전 관리 실무(심화)」 과정에서 배움. 오늘은 **pull 먼저 하는 습관**만 들이면 충분

## 6. 오늘의 핵심 루틴
> 수업 → 내용 정리 → 파일 수정 → **add → commit → push** (매일 조금씩 기록하기)