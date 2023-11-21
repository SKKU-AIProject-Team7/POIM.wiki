# Branch

`Main` , `Dev` , `Feat` 의 세 가지를 사용하도록 합니다.

- `Main` Branch
    - Release를 해도 문제가 없는 상태
    - `Main` 에 게시된 상태는 각자 Team Leader들의 주도 하에 즉시 배포되도록 합니다.
        - 클라우드 or Local 결정이나 CD/CI는 자율로 사용하되, 첫 번째 팀장 미팅에서 결정합시다
- `Dev` Branch
    - 다음 Release를 개발하는 상태
    - 하나의 Function이 완벽히 개발되었을 때 자주자주 Dev에 반영하도록 합니다.
        - “완벽히 개발”이란, 기능구현뿐 아니라 국지적 테스트까지 완료된 상태를 말합니다.
- `Feat` Branch
    - 새로운 기능 개발 및 버그 수정이 필요할 때마다 `Dev` 로부터 분기한 상태
    - Issue를 개설하고, Issue Branch를 생성하여 분기합니다.
    - 한 브랜치는 반드시 한 사람이 관리한다.
        - 공동으로 작업을 진행해야 할 만큼 큰 Feature는 Branch를 나눕시다.
        - 단, 파인튜닝과 같이, 여러 학습을 함께 진행하고 논의하여 적용해야 할 경우만 예외로 합니다.
    - **반드시**, `Dev`에 직접 Merge하지 말 것.
        - PR을 생성하여 각 팀(FE, BE, AI)의 멤버에게 Code Review를 받은 이후 squash-merge합니다.
    

# Commit Message Rule

- Commit message는 반드시 아래와 같이 semantic commit messages rule을 따르도록 합니다.
- subject의 첫글자는 반드시 대문자여야 합니다.
    - 한글도 가능하며, 한글은 당연히 예외로 합니다.
    

### Format: `<Issue Number>-<type>(<scope>): <subject>`

- `<scope>` is optional

## Example

```
1-feat: Add hat wobble
  ^--^  ^------------^
  |     |
  |     +-> Summary in present tense.
  |
  +-------> Type: chore, docs, feat, fix, refactor, style, or test.
```

More Examples:

- `feat`: (new feature for the user, not a new feature for build script)
- `fix`: (bug fix for the user, not a fix to a build script)
    - 대부분 위 두 개만 사용하시게 될 겁니다.
- `docs`: (changes to the documentation)
- `style`: (formatting, missing semi colons, etc; no production code change)
- `refactor`: (refactoring production code, eg. renaming a variable)
- `test`: (adding missing tests, refactoring tests; no production code change)
- `chore`: (updating grunt tasks etc; no production code change)