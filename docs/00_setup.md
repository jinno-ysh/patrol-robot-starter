# 0단계 — 개발 환경과 저장소 준비 (1주차 첫날)

목표: Python과 Webots가 이 폴더에서 동작하고, 비공개 GitHub 저장소에 첫 커밋이 올라간 상태를 만든다.

> 명령어는 Windows PowerShell 기준이다. 모든 명령은 `patrol-robot` 폴더에서 실행한다.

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

## 0-2. 폴더 구조와 가상환경 만들기 (필수)

**할 일**
- 아래 폴더를 만든다. 빈 폴더는 Git에 올라가지 않으므로 각 폴더에 빈 파일 `.gitkeep`을 넣는다.
  - `worlds/`, `controllers/patrol_controller/`, `scripts/`, `models/`, `photos/`, `results/`, `week1/`~`week4/`
- `.venv` 가상환경을 만들고 켠다.
  - 만들기: `python -m venv .venv`
  - 켜기: `.\.venv\Scripts\Activate.ps1` (프롬프트 앞에 `(.venv)`가 붙으면 성공)
  - "스크립트를 실행할 수 없습니다" 오류가 나면 `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`를 한 번 실행한다.
- `requirements.txt`를 만든다: `ultralytics`, `opencv-python`, `numpy` (한 줄에 하나씩)
- 가상환경을 켠 상태에서 `pip install -r requirements.txt`로 설치한다. PyTorch가 함께 설치되어 약 1GB, 몇 분 걸린다.
- `.gitignore`를 만든다: `.venv/`, `*.pt`, `__pycache__/`, `*.mp4`, `results/**/*.jpg`
  - `results/*.jpg`라고 쓰면 `results/week2/` 같은 하위 폴더의 이미지는 빠지지 않으므로 `**`를 쓴다.

**완료 확인**
- [ ] `.venv`가 활성화된 터미널에서 `python -c "import ultralytics, cv2, numpy; print('OK')"`가 `OK`를 출력한다.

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
- [ ] Preferences에 `.venv` 안의 `python.exe` 경로가 들어가 있다.

---

## 0-5. GitHub 비공개 저장소와 첫 커밋 (필수)

**할 일**
- 커밋 작성자 정보를 한 번 설정한다.
  - `git config --global user.name "GitHub 아이디"`
  - `git config --global user.email "이메일"` (GitHub **Settings → Emails**의 `...@users.noreply.github.com` 주소를 쓰면 개인 이메일이 공개되지 않는다)
- 로컬 저장소를 만들고 첫 커밋을 한다: `git init -b main` → `git add .` → `git commit -m "0단계: 개발 환경 준비"`
- GitHub 웹에서 **New repository** → **Private**으로 저장소를 만든다. README·.gitignore 추가는 체크하지 않는다(로컬 파일과 충돌한다).
- 연결하고 올린다: `git remote add origin <저장소 주소>` → `git push -u origin main`
  - 처음 push할 때 GitHub 로그인 창이 뜨면 브라우저로 로그인한다.
- 멘토를 Collaborator로 초대한다(GitHub 웹 → 저장소 **Settings → Collaborators**).

**완료 확인**
- [ ] GitHub 저장소가 Private이고, 첫 커밋이 보인다.
- [ ] 멘토 초대를 보냈다.

---

## 이번 단계 제출

- GitHub 저장소 링크
- `env_check.py` 실행 결과 캡처
