Git과 GitHub를 사용하여 코드를 업로드하는 절차는 다음과 같습니다. 💻

-----

### 1단계: Git 설치 및 초기 설정

컴퓨터에 Git이 설치되어 있지 않다면 먼저 설치해야 합니다.

1.  **Git 설치**: [[Git 공식 웹사이트](https://git-scm.com/)](https://git-scm.com/)에서 자신의 운영체제에 맞는 Git을 다운로드하여 설치합니다.
2.  **Git 초기 설정**: 터미널(Git Bash, 명령 프롬프트, 터미널 등)을 열고 사용자 이름과 이메일을 설정합니다. 이는 Git 커밋 기록에 남게 됩니다.
    ```bash
    git config --global user.name "Your GitHub Username"
    git config --global user.email "your_email@example.com"
    ```

-----

### 2단계: 로컬 저장소 생성 및 코드 추가

`index.html`과 `my_model` 폴더가 있는 프로젝트 폴더를 Git 로컬 저장소로 만듭니다.

1.  **프로젝트 폴더로 이동**: 터미널에서 `cd` 명령어를 사용해 프로젝트 폴더로 이동합니다.
    ```bash
    cd /path/to/your/project
    ```
2.  **Git 초기화**: 현재 폴더를 Git 저장소로 초기화합니다.
    ```bash
    git init
    ```
3.  **파일 추적**: 모든 파일을 Git의 관리 대상(staging area)에 추가합니다.
    ```bash
    git add .
    ```
4.  **커밋**: 추가된 파일들을 확정하고 커밋 메시지를 작성합니다.
    ```bash
    git commit -m "Initial commit for Teachable Machine project"
    ```

-----

### 3단계: GitHub 원격 저장소에 업로드

GitHub에 빈 저장소를 만들고 로컬 저장소와 연결합니다.

1.  **GitHub 저장소 생성**: GitHub 웹사이트에 로그인한 후, 오른쪽 상단의 '+' 버튼을 눌러 \*\*'New repository'\*\*를 클릭합니다.
      * **Repository name**: 원하는 저장소 이름을 입력합니다(예: `teachable-machine-pose`).
      * **Public** 또는 **Private**을 선택합니다.
      * `README.md`나 다른 파일은 **추가하지 않고** 저장소를 생성합니다.
2.  **원격 저장소 연결**: 생성된 GitHub 저장소 페이지에 나오는 명령어들을 복사하여 터미널에 붙여넣습니다.
      * 보통 다음과 같은 형식을 가집니다:
        ```bash
        git remote add origin https://github.com/YourUsername/your-repo-name.git
        git branch -M main
        ```
3.  **푸시**: 로컬 저장소의 코드를 GitHub 원격 저장소로 업로드합니다.
    ```bash
    git push -u origin main
    ```

이제 GitHub 저장소 페이지를 새로고침하면 업로드된 코드를 확인할 수 있습니다.