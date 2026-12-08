# SourceGit Classic (Preview)

[![license](https://img.shields.io/github/license/Bo-sung/sourcegit.svg)](LICENSE)
[![upstream](https://img.shields.io/badge/upstream-sourcegit--scm%2Fsourcegit%20v2026.23-blue)](https://github.com/sourcegit-scm/sourcegit)

오픈소스 Git GUI 클라이언트 [SourceGit](https://github.com/sourcegit-scm/sourcegit)을 기반으로, **한국어(`ko_KR`) 환경 중심의 사용성**과 **SourceTree 스타일의 클래식(Classic) UI**를 추가한 개인 포크입니다.

> [!NOTE]
> 본 저장소는 공식 SourceGit 배포판이 아닌 **개인 포크(`Bo-sung/sourcegit`) 프리뷰(Preview)** 입니다.
> 원본 SourceGit의 기능과 기본 레이아웃은 그대로 유지되며, 설정에서 언제든 원본 UI로 되돌릴 수 있습니다.
> 현재 구현 범위와 남은 검증 항목은 [Docs/HANDOFF.md](Docs/HANDOFF.md) 및 [Docs/ALL_TESTS_STATUS_20261110.md](Docs/ALL_TESTS_STATUS_20261110.md)를 참고해 주세요.

---

## 이 포크의 핵심 포인트

1. **SourceTree 스타일의 클래식 UI 추가 (선택형)**
   - 상단 주요 Git 명령 툴바(커밋, 풀, 푸시, 패치, 브랜치, 병합, 스태시, Git Flow 등)와 `더 보기…` 오버플로 메뉴 제공
   - 좌측 **작업 공간 탐색** 레일(`파일 상태`, `히스토리`, `스태시`)을 기존 브랜치/리모트 트리 위에 배치
   - 원본 SourceGit의 저장소 엔진·뷰모델·명령 경로를 그대로 재사용하며, 환경설정에서 **`클래식 UI 사용 (재시작 필요)`** 옵션 하나로 원본 UI와 자유롭게 전환 가능
2. **한국어(`ko_KR`) 베이스 UX**
   - Windows 설치 프로그램 최초 설치 시 **한국어(`ko_KR`) + 클래식 UI 활성화** 기본 설정을 자동 적용
   - 클래식 툴바·탐색 레일·전송 대상 요약·오류 진단 안내·서브모듈 업데이트 대화상자 등 추가 UI 전반을 한국어 중심으로 구성 (영어 `en_US`도 동시 지원)
3. **실무 워크플로 편의 개선**
   - Fetch/Pull/Push 시 엔드포인트·추적 브랜치 매핑 요약 및 인증/TLS/저장소 오류 진단 안내 강화
   - 서브모듈 상태 표시 및 업데이트 옵션(`--init`, `--recursive`, 원격 추적 브랜치 등) 안내 개선
   - Git Flow 사용 전 외부 `git-flow` CLI 설치 여부 사전 확인 및 안내
4. **원본 SourceGit과 완전 격리된 Windows 프리뷰 배포**
   - 설치 폴더 내부 `data\` 폴더를 사용하는 포터블 설정 모드로 동작해 기존 SourceGit의 `%APPDATA%\SourceGit` 설정을 읽거나 덮어쓰지 않음
   - 프리뷰 빌드에서는 업스트림 자동 업데이트 감지를 컴파일 단계에서 제거하여, 원본 업데이트로 포크가 덮어써지지 않음

---

## Windows에서 설치하기

### 사전 준비

1. **Git for Windows (필수, 2.25.1 이상)**
   - 이 앱은 `git` 실행 파일을 내장하지 않습니다. 먼저 공식 [Git for Windows](https://git-scm.com/download/win)를 설치해 주세요.
   - **MSYS Git은 지원되지 않습니다.**
   - 설치 후 자동 인식이 되지 않으면 앱 환경설정에서 `git.exe` 경로를 직접 지정할 수 있습니다.
2. **Git Flow CLI (선택 — Git Flow 기능을 쓰는 경우만)**
   - Git for Windows 2.51.1 이후 `git-flow`가 기본 포함되지 않습니다.
   - [git-flow-next Releases](https://github.com/gittower/git-flow-next/releases)에서 다운로드 → 압축 해제 후 `git-flow.exe`로 이름 변경 → `$GIT_INSTALL_DIR\cmd` 폴더에 복사하거나 `PATH`에 추가하세요.

---

### 방법 1: Windows 설치 프로그램(`.exe`)으로 설치 (권장)

Windows 10/11 x64 환경에서 **.NET 런타임 별도 설치 없이**, **관리자 권한 없이** 바로 설치할 수 있습니다.

1. [Releases](https://github.com/Bo-sung/sourcegit/releases) 페이지에서 최신 `SourceGitClassic-Preview-*-win-x64-setup.exe` 파일을 다운로드합니다.
2. 다운로드한 `.exe` 파일을 실행합니다.
   - **Windows SmartScreen 경고가 뜨는 경우**: 코드 서명이 없는 프리뷰 빌드이므로 "Windows의 PC 보호" 창이 표시될 수 있습니다. **`추가 정보`** → **`실행`**을 클릭해 계속 진행하세요.
3. 안내에 따라 설치를 완료합니다.
   - 기본 설치 경로: `%LOCALAPPDATA%\Programs\SourceGitClassic` (현재 사용자 전용, 관리자 권한 불필요)
   - 시작 메뉴 바로가기가 함께 생성됩니다.
4. 설치 완료 후 **SourceGit Classic Preview**를 실행합니다.
   - 최초 실행 시 **한국어 + 클래식 UI**가 기본 적용되며, 기존 저장소 목록이나 자격 증명이 포함되지 않은 깨끗한 상태로 시작합니다.

#### 데이터 격리·업데이트·제거 안내

| 항목 | 동작 방식 |
| --- | --- |
| **설정·캐시 저장 위치** | 설치 폴더 내부 `{설치경로}\data\` (`%APPDATA%\SourceGit`과 완전히 분리됨) |
| **UI 모드 전환** | `환경설정` → **`클래식 UI 사용 (재시작 필요)`** 체크/해제 후 앱 재시작 |
| **업데이트** | 자동 업데이트 비활성화. 새 버전 설치 파일(`.exe`)을 실행해 덮어쓰기 설치 (기존 `data\preference.json` 유지) |
| **제거** | Windows `설정 → 앱 → 설치된 앱`에서 `SourceGit Classic Preview` 제거 (사용자 설정 보존을 위해 `data\` 폴더는 유지됨) |

---

### 방법 2: 소스에서 직접 빌드 및 설치 프로그램 생성 (개발자용)

> [!IMPORTANT]
> 본 프로젝트는 `net10.0`을 타깃으로 하므로 **.NET 10 SDK**(예: `10.0.403`)가 필요합니다.
> 시스템 기본 `dotnet`이 .NET 9 이하이면 `NETSDK1045` 오류가 발생합니다.

#### 1) 저장소 클론 (서브모듈 포함)

`depends/AvaloniaEdit` 서브모듈이 포함되어 있으므로 `--recurse-submodules` 옵션으로 클론하세요.

```powershell
git clone --recurse-submodules -b classic https://github.com/Bo-sung/sourcegit.git
cd sourcegit
```

이미 클론한 상태라면 서브모듈을 초기화합니다.

```powershell
git submodule update --init --recursive
```

#### 2) 빌드 및 격리 개발 실행

사용자 전역 Git 설정이나 원본 SourceGit 설정을 건드리지 않고 빌드·실행하려면 제공된 스크립트를 사용하세요.

```powershell
# Debug 빌드 및 포터블 격리 실행
powershell -ExecutionPolicy Bypass -File .\tools\Start-ClassicDev.ps1 -Configuration Debug

# Release 빌드 + 특정 저장소 바로 열기
powershell -ExecutionPolicy Bypass -File .\tools\Start-ClassicDev.ps1 -Configuration Release -Repository C:\path\to\repo
```

또는 일반 `dotnet` 명령으로도 빌드할 수 있습니다.

```powershell
dotnet build src/SourceGit.csproj -c Release
```

#### 3) 자동화 테스트 실행

```powershell
powershell -ExecutionPolicy Bypass -File .\tools\Invoke-IsolatedGitEnv.ps1 "dotnet test tests/SourceGit.Tests/SourceGit.Tests.csproj -c Release"
```

#### 4) Windows 설치 프로그램(`.exe`) 직접 패키징

`tools/Publish-ClassicPortable.ps1` 스크립트로 self-contained 게시 + Inno Setup 설치 파일 생성을 재현할 수 있습니다. 자세한 사전 조건과 검증 기록은 [Docs/LOCAL_DISTRIBUTION_20261110.md](Docs/LOCAL_DISTRIBUTION_20261110.md)를 참고하세요.

```powershell
powershell -ExecutionPolicy Bypass -File .\tools\Publish-ClassicPortable.ps1
```

---

## 기본 제공 기능 (SourceGit 기반)

원본 SourceGit이 제공하는 주요 기능을 그대로 사용할 수 있습니다.

- **시각적 커밋 그래프** 및 다크/라이트/커스텀 테마 ([sourcegit-theme](https://github.com/sourcegit-scm/sourcegit-theme))
- **다국어 지원**: 한국어, English, 日本語, 简体中文, 繁體中文, Deutsch, Español, Français 등
- **GUI Git 작업**: Clone / Fetch / Pull / Push / Merge / Rebase / Reset / Revert / Cherry-pick / Amend / Squash / Interactive Rebase
- **저장소 관리**: 브랜치, 리모트(리모트별 SSH 키 지원), 태그, 스태시, 서브모듈, 워크트리, 아카이브
- **Diff & 이력**: 파일 히스토리, Blame, 리비전·브랜치 Diff, 이미지 Diff(나란히/스와이프/블렌드), 패치 저장/적용
- **생산성 기능**: 커밋 검색, Git 명령 로그, GitFlow, Git LFS, Bisect, 이슈 링크, 워크스페이스, 커스텀 액션, 외부 에디터 연동, AI 커밋 메시지 생성(OpenAI 호환 API), Conventional Commit 헬퍼

### 커맨드라인 실행

```text
SourceGit.exe <DIR>                      # 저장소 열기 (기존 인스턴스 재사용 또는 새 창)
SourceGit.exe --history <FILE_OR_DIR>    # 파일 또는 폴더의 커밋 히스토리 보기
SourceGit.exe --blame <FILE_PATH>        # 파일 Blame 보기 (HEAD 기준)
```

### 외부 에디터 수동 지정

포터블 버전의 VS Code 등을 자동 감지하지 못할 경우, 데이터 폴더(`{설치경로}\data\`)에 `external_editors.json` 파일을 추가해 경로를 지정할 수 있습니다.

```json
{
  "tools": {
    "Visual Studio Code": "D:\\VSCode\\Code.exe"
  },
  "excludes": [
    "Visual Studio Community 2019"
  ]
}
```

### 스크린샷 (원본 SourceGit 기준)

- Dark Theme

  ![Theme Dark](./screenshots/theme_dark.png)

- Light Theme

  ![Theme Light](./screenshots/theme_light.png)

---

## 관련 문서

- [Docs/HANDOFF.md](Docs/HANDOFF.md) — 포크 아키텍처, 빌드·테스트 절차, 알려진 미완료 항목
- [Docs/LOCAL_DISTRIBUTION_20261110.md](Docs/LOCAL_DISTRIBUTION_20261110.md) — Windows 프리뷰 설치 프로그램 빌드·격리·스모크 검증 기록
- [Docs/ALL_TESTS_STATUS_20261110.md](Docs/ALL_TESTS_STATUS_20261110.md) — 자동화·GUI·성능 검증 현황
- [Docs/SOURCEGIT_CLASSIC_UX_IMPLEMENTATION_PLAN.md](Docs/SOURCEGIT_CLASSIC_UX_IMPLEMENTATION_PLAN.md) — Classic UX 구현 계획
- [Docs/DECISIONS.md](Docs/DECISIONS.md) — 주요 설계 결정(D01–D08)

---

## 라이선스 및 출처

- 본 프로젝트는 [sourcegit-scm/sourcegit](https://github.com/sourcegit-scm/sourcegit)의 포크이며 원저작자의 **MIT 라이선스**([LICENSE](LICENSE))를 그대로 따릅니다.
- 제3자 컴포넌트 고지는 [THIRD-PARTY-LICENSES.md](THIRD-PARTY-LICENSES.md)를 참고해 주세요.
- macOS / Linux 설치 방법 및 원본 프로젝트 상세 문서는 [업스트림 README](https://github.com/sourcegit-scm/sourcegit#readme)를 참고해 주세요.
