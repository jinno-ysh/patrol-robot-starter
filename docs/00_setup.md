# 0단계 — 개발 환경과 저장소 준비 (1주차 첫날)

목표: Python과 Webots가 이 폴더에서 동작하고, 비공개 GitHub 저장소에 첫 커밋이 올라간 상태를 만든다.

> 명령어는 Windows PowerShell 기준이다. 0-2단계에서 저장소를 내려받은 뒤에는 모든 명령을 `patrol-robot` 폴더에서 실행한다.

---

## 0-1. 프로그램 설치 확인 (필수)

**먼저 할 일:** Python 3.10 이상, Git, VS Code, Webots를 설치한다. Python 설치 때 "Add python.exe to PATH"를 체크한다.

**할 일**
- 터미널에서 `python --version`, `git --version`을 실행해 버전을 확인한다.
- Webots를 열어 기본 예제 월드가 재생되는지 확인한다(처음 실행 때 예제 파일을 내려받느라 조금 걸릴 수 있다).
- 명령을 찾을 수 없다는 오류가 나면 설치할 때 PATH 등록을 빠뜨린 것이다. 다시 설치하거나 터미널을 새로 연다.

**완료 확인**
- [ ] Python 3.10 이상, Git 버전이 출력된다.
- [ ] Webots가 열리고 기본 예제 월드가 재생된다.

---

## 0-2. 내 저장소 만들고 내려받기, 가상환경 만들기 (필수)

**먼저 할 일:** GitHub 계정을 만들고 이메일 인증까지 끝낸다.

**할 일**
- 멘토가 알려 준 **시작용 저장소** 주소를 열고, **Use this template → Create a new repository**를 누른다.
  - 저장소 이름: `patrol-robot`
  - 공개 범위: **Private** (실습 사진과 코드가 올라가므로 반드시 비공개)
- 커밋 작성자 정보를 한 번 설정한다.
  - `git config --global user.name "GitHub 아이디"`
  - `git config --global user.email "이메일"` (GitHub **Settings → Emails**의 `...@users.noreply.github.com` 주소를 쓰면 개인 이메일이 공개되지 않는다)
- 작업할 위치(예: `문서` 폴더)에서 터미널을 열고 내 저장소를 내려받는다.
  - `git clone https://github.com/내아이디/patrol-robot.git`
  - 처음이라 GitHub 로그인 창이 뜨면 브라우저로 로그인한다.
  - 경로에 한글이나 공백이 없는 위치를 권한다(0-4단계에서 문제가 생길 수 있다).
- 내려받은 `patrol-robot` 폴더로 들어가(`cd patrol-robot`) `.venv` 가상환경을 만들고 켠다.
  - 만들기: `python -m venv .venv`
  - 켜기: `.\.venv\Scripts\Activate.ps1` (프롬프트 앞에 `(.venv)`가 붙으면 성공)
  - "스크립트를 실행할 수 없습니다" 오류가 나면 `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`를 한 번 실행한다.
- 가상환경을 켠 상태에서 `pip install -r requirements.txt`로 설치한다. PyTorch가 함께 설치되어 약 1GB, 몇 분 걸린다.
- **이미 들어 있는 파일을 열어 읽어 본다.** 직접 만들지 않았어도 왜 있는지는 알아야 한다.
  - `requirements.txt`: 어떤 패키지가 적혀 있나? `import`할 때 이름과 같은가?
  - `.gitignore`: `.venv/`와 `*.pt`는 왜 GitHub에 올리지 않을까? `results/*.jpg`가 아니라 `results/**/*.jpg`로 쓴 이유는?
  - 폴더마다 있는 `.gitkeep`: 빈 파일인데 왜 있을까? (힌트: Git은 빈 폴더를 올리지 않는다)

**완료 확인**
- [ ] GitHub에 내 `patrol-robot` 저장소가 **Private**으로 만들어져 있다.
- [ ] `.venv`가 활성화된 터미널에서 `python -c "import ultralytics, cv2, numpy; print('OK')"`가 `OK`를 출력한다.
- [ ] `.gitignore`의 각 줄이 무엇을 빼는지 설명할 수 있다.

---

## 0-3. 환경 점검 스크립트 (필수)

**할 일**
- `scripts/env_check.py`를 만든다. 다음을 차례로 확인해 항목마다 `OK` / `실패` / `없음`을 출력한다.
  - Python 버전(`sys.version_info`)
  - 패키지 버전(`importlib.metadata.version("ultralytics")` 등)
  - 웹캠 열림 여부(`cv2.VideoCapture(0)`로 한 장 읽어 보기)
- 실행해서 결과를 확인한다: `python scripts\env_check.py`

**완료 확인**
- [ ] 스크립트가 모든 항목을 "OK"로 출력한다. 웹캠이 없으면 "없음"으로 나와도 된다(사진으로 대신함).

---

## 0-4. Webots가 가상환경의 Python을 쓰게 설정 (필수)

Webots 컨트롤러는 기본적으로 시스템 Python을 쓴다. 3주차에 컨트롤러 안에서 YOLO를 쓰려면 가상환경 Python을 지정해야 한다.

**할 일**
- 가상환경을 켠 터미널에서 Python 전체 경로를 출력한다: `python -c "import sys; print(sys.executable)"`
- Webots 메뉴 **Tools → Preferences → Python command**에 그 경로를 넣는다.
- 경로에 한글이나 공백이 있으면 Webots가 인식하지 못할 수 있다. 컨트롤러가 실행되지 않으면 멘토와 상의한다.

**완료 확인**
- [ ] Preferences에 `.venv` 안의 `python.exe` 경로가 들어가 있다. **Preferences 창을 닫았다가 다시 열어도** 그대로 남아 있다(`python`으로 되어 있으면 저장되지 않은 것이다).

---

## 0-5. 첫 커밋·push와 멘토 초대 (필수)

**할 일**
- 0-3단계에서 만든 `scripts/env_check.py`를 커밋하고 GitHub에 올린다. 내가 만든 첫 커밋이 된다.
  - `git status`로 바뀐 파일을 확인한다. `.venv`가 목록에 없어야 한다(`.gitignore`가 빼 준다).
  - `git add scripts/env_check.py` → `git commit -m "0-3단계: 환경 점검 스크립트 추가"` → `git push`
- 멘토를 Collaborator로 초대한다(GitHub 웹 → 내 저장소 **Settings → Collaborators → Add people**, 멘토 아이디는 멘토가 알려 준다).
- 앞으로 단계를 하나 끝낼 때마다 같은 방법(`add` → `commit` → `push`)으로 올린다.

**완료 확인**
- [ ] GitHub 내 저장소에서 `env_check.py` 커밋이 보인다.
- [ ] 멘토 초대를 보냈다.

---

## 이번 단계 제출

- GitHub 저장소 링크
- `env_check.py` 실행 결과 캡처
