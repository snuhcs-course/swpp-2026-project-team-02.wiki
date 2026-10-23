# Iteration 2 AI Collaboration Prompt Log

This page preserves the available input prompts in their original wording. Report-generation prompts are excluded. Additional project-session prompts are in [Iteration 2 AI Collaboration Prompt Log – Exported Sessions](AI-Collaboration-Prompt-Log-Exported-Sessions-Iteration-2). The supplied Android development report summarizes prompt-writing practices but does not include those prompt originals.

## Backend Design and Implementation

**Original prompt (verbatim):**

> ## Task 2. BE 구현
>
> ### 요구사항
>
> - 기존 `schedule_adjuster`의 일정 구조와 조정 로직을 개선합니다.
> - 계획 생성 응답에서 사용하는 `schedule_csv_file`을 계획 식별자로 활용합니다.
> - FE가 전달한 실패 일정의 `schedule_id`와 기존 일정 목록을 이용해 조정합니다.
> - 조정 결과를 응답으로 반환하고, 선택한 기존 계획 파일에 갱신합니다.
> - 계획 선택 화면에서 필요한 계획 목록 조회 흐름을 구현하거나 기존 생성 응답을 활용할 수 있게 지원합니다.
>
> ### 제출물
>
> - FE 연동이 가능한 계획 조정·갱신 흐름
> - 요청·응답 예시와 로컬 실행 방법
>
> 이 task를 구현할 거야. 우선 iter1의 design document와 현재 구현된 내용을 확인하고, Task 2에 필요한 BE 구현에 대한 design 문서를 작성해 줘.


**Original prompt (verbatim):**

> 작성한 내용을 documents/iter2 디렉토리에 저장해


**Original prompt (verbatim):**

> 계획한 내용의 구현을 시작해. 구현할 때는 이전에 정의된 FE-BE api contract를 준수해. 구현 후 구현 내용을 설명하고, 구현 결과의 검증은 아직 하지 마.


**Original prompt (verbatim):**

> 앱의 동작을 검증하고, 기능의 동작 방식을 설명해


## FE-BE Integration and Branch Work

**Original prompt (verbatim):**

> FE 담당 팀원이 구현한 내용을 설명했어. integration에 필요한 조건이 다 갖춰졌는지 검사해줘.
>
> 백엔드 테스트와 Android 테스트,빌드,lint를 자동으로 확인하는 CI를 추가했습니다. 커버리지 리포트와 APK도 저장하도록 구성했습니다.
> 메인 페이지 -> 생성한 계획 목록 -> 놓친 학습 일정 선택 -> 계획 조정 흐름을 구현했습니다. 오류 시 기존 계획을 유지하고, 조정 요청이 자동으로 중복 전송되는 문제도 수정했습니다.
> 백엔드 연동은 전달한 계획 파일과 가용 시간을 사용하고, 조정 결과를 같은 파일에 저장하는 처리가 반영된 뒤 추가 확인이 필요합니다.


**Original prompt (verbatim):**

> 팀원은 feat/iteration2-plan-adjustment 브랜치에서 작업 중이야.


**Original prompt (verbatim):**

> 그럼 현재까지 진행한 내용을 위의 팀원이 보낸 것처럼 간단하게 정리해서 여기에 써줘


**Original prompt (verbatim):**

> 이제 현재 iter-2-BE 브랜치에 커밋해줘


**Original prompt (verbatim):**

> documents 디렉토리는 커밋에 포함하지 마


**Original prompt (verbatim):**

> main 브랜치에 올릴 pull request를 작성해줘


**Original prompt (verbatim):**

> FE-BE를 통합하고 현재 범위의 demo를 구현해줘


**Original prompt (verbatim):**

> iteration 2에서 구현한 BE에 스케줄 생성/조정을 위한 AI 호출도 구현한 거 맞아?


## Local Android Execution

**Original prompt (verbatim):**

> Android studio에서 프로젝트 빌드를 하고 에뮬레이터로 실행하고 싶은데, 방법을 자세하게 알려줘


**Original prompt (verbatim):**

> The project is using an incompatible version (AGP 9.4.1) of the Android Gradle plugin. Latest supported version is AGP 9.3.0

**Original prompt (verbatim):**

> Run 버튼을 눌러도 에뮬레이터가 켜지지 않아


## Demo Completion

**Original prompt (verbatim):**

> Task 2. Iteration 2 Demo 통합·기능 테스트·안내 자료\
> \- FE와 BE 변경사항을 결합해 iteration-2-demo 브랜치를 만들고, 동작하는 Demo를 push합니다.\
> \- 계획 생성부터 계획 목록 조회, 놓친 일정 선택, 계획 조정과 저장까지 앱에서 확인합니다.\
> \- 충돌·timeout 등 주요 오류 흐름과 CI 결과를 확인합니다.\
> \- 브랜치 루트의 README.md에 데모 실행 환경, 설정·실행 방법, 구현 기능과 Iteration 2의 주요 진척을 작성합니다.\
> \- README.md의 정확한 형식은 아래를 참고해주세요.\
> 완료 기준: 다른 팀원이 README를 따라 데모를 실행할 수 있고, 영상에서 핵심 흐름을 확인할 수 있으며, 통합 코드와 테스트 결과가 iteration-2-demo 브랜치에 반영되어 있습니다.
>
> README.md 형식
>
> Create a separate branch named `iteration-2-demo` and push your working demo code to this branch.Include a `README.md` file in the root of the branch containing:
>
> - **How to run your demo**
>   - Clear setup and execution instructions
>   - The development/execution environment you used
> - **What your demo demonstrates**
>   - Features implemented
>   - Major progress made during Iteration 2
> - **A short demo video (not needed in README.md)**
>   - Show the key functionalities of your implementation.
>   - The video does not need to be polished or professionally edited. It just needs to clearly demonstrate that the key features are working.
>
> 제시된 task 2의 구현 상황을 점검하고, 구현이 완료되었다면 commit 및 push해줘.
