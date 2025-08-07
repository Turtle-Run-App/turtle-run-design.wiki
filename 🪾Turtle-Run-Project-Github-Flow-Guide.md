# GitHub Flow 및 Branch 관리 가이드

TurtleRun 프로젝트는 기본적으로 [GitHub Flow](https://docs.github.com/ko/get-started/quickstart/github-flow)를 따르며, 아래와 같은 추가 규칙을 적용합니다.

---

## 1. GitHub Flow란?

GitHub Flow는 다음과 같은 간단한 원칙을 따르는 브랜치 기반 개발 전략입니다.

1. `main` 브랜치는 항상 배포 가능한 상태로 유지합니다.
2. 새로운 작업은 항상 별도의 브랜치(feature branch)에서 시작합니다.
3. 작업이 완료되면 Pull Request(PR)를 생성하여 코드 리뷰를 진행합니다.
4. 리뷰 및 테스트가 끝나면 `main` 브랜치에 merge합니다.
5. 배포가 필요하면 `main` 브랜치에서 배포합니다.

---

## 2. TurtleRun 프로젝트의 브랜치 관리 규칙

### 2-1. 브랜치 전략

- 브랜치는 `main`과 feature branch로 관리합니다.
- 각 작업은 GitHub Project에서 생성된 issue(티켓) 단위로 진행합니다.
- 티켓(issue) 하나당 일반적으로 하나의 브랜치/PR로 작업합니다.
- 브랜치 이름은 GitHub issue에서 `Create branch`로 생성했을 때의 이름(예: `123-fix-login-bug`)을 사용합니다.

### 2-2. PR 및 Merge 규칙

- PR 제목은 작업 내용을 가장 잘 나타내는 commit convention에 맞는 메시지로 작성합니다.
- PR은 **squash merge**로 관리하여, main에는 하나의 커밋만 남도록 합니다.

---

## 3. 브랜치 의존성 관리 (Linear Workflow) ⭐️

여러 작업이 순차적으로 의존하는 경우, main 브랜치의 커밋 히스토리를 최대한 linear하게 유지하는 것을 원칙으로 합니다.

### 3-1. 브랜치 의존성 관리 방법

- 다른 작업에 의존성이 생기면, 해당 브랜치를 base로 새로운 브랜치를 생성합니다.
- base branch가 main에 merge되면, 의존 브랜치는 rebase pull을 받아 main을 linear하게 유지합니다.

#### 예시 다이어그램 (gitGraph)

```mermaid
gitGraph
   commit id: "main"
   branch feat/100-base
   checkout feat/100-base
   commit id: "base 작업"
   branch feat/101-dependent
   checkout feat/101-dependent
   commit id: "의존 작업"
   checkout feat/100-base
   checkout main
   merge feat/100-base
   checkout feat/101-dependent
   commit id: "(여기서 feat/101-dependent 브랜치를 main 기준으로 rebase)"
```

> ⚠️ gitGraph에서는 rebase를 직접적으로 표현할 수 없습니다. 위 다이어그램에서 마지막 커밋 이후, 실제로는 feat/101-dependent 브랜치를 main 기준으로 rebase하여 linear하게 만듭니다.

#### git 명령어 예시

```bash
# base 브랜치에서 작업
git checkout -b feat/100-base
# ...작업 후 PR & merge...

# 의존 브랜치 생성
git checkout -b feat/101-dependent feat/100-base
# ...작업...

# base 브랜치가 main에 merge된 후
git checkout feat/101-dependent
git fetch origin
git rebase origin/main
```

---

## 4. (선택) Sub branch 전략

대규모 작업이 필요한 경우에만 sub branch 전략을 사용할 수 있습니다.  
단, 관리가 복잡하고 병목이 생길 수 있으므로, 가급적 main과 feature branch만 사용하는 것을 권장합니다.

### 4-1. Sub branch 관리 방식

- 큰 작업은 sub branch를 두고, 해당 sub branch에서 여러 PR을 **squash merge**로 각각 단일 커밋으로 합칩니다.
- sub branch에는 feature branch PR이 squash merge로 합쳐진 단일 커밋들만 존재해야 합니다.
- sub branch를 main에 merge할 때는 **fast-forward merge**를 사용하여, feature PR의 squash 커밋들이 main에 그대로 남도록 합니다.
- 만약 sub branch에 squash commit 이외의 커밋(즉, sub branch에만 존재하는 커밋)이 하나라도 있다면, sub branch 전체를 **squash merge**해서 main에 merge합니다. (이 경우, sub branch의 커밋 히스토리는 main에 남지 않습니다)

#### Sub branch 관리 예시 (gitGraph)

```mermaid
gitGraph
   commit id: "main"
   branch sub/feature-x
   checkout sub/feature-x
   branch feat/123-part1
   checkout feat/123-part1
   commit id: "part1 squash PR"
   checkout sub/feature-x
   merge feat/123-part1
   branch feat/124-part2
   checkout feat/124-part2
   commit id: "part2 squash PR"
   checkout sub/feature-x
   merge feat/124-part2
   checkout main
   merge sub/feature-x
```

> ⚠️ sub branch에 직접 커밋(예: hotfix, rebase, manual commit 등)이 없는 경우에만 fast-forward merge가 가능하며, 이때 main에는 feature PR의 squash 커밋들이 그대로 보존됩니다.
> sub branch에 직접 커밋이 있다면, 아래처럼 전체를 squash merge해야 합니다.

#### sub branch 전체를 squash merge 하는 예시

```bash
# sub branch에 squash commit 이외의 커밋이 있을 때
# (sub branch 전체를 squash해서 main에 merge)
git checkout main
git merge --squash sub/feature-x
git commit -m "sub/feature-x 전체 squash merge"
```

---

## 5. 요약

- **main**과 **feature branch** 중심의 단순한 브랜치 전략을 권장합니다.
- 여러 작업이 의존하는 경우, 브랜치 의존성 관리(Linear Workflow)를 적극적으로 활용합니다.
- 대규모 작업이 필요한 경우에만 sub branch 전략을 사용하며, 관리 규칙을 반드시 준수합니다.
- 모든 PR은 squash merge를 기본으로 하되, sub branch의 경우 상황에 따라 forward merge를 사용합니다.
- 브랜치 의존성은 rebase로 main을 linear하게 유지합니다.
