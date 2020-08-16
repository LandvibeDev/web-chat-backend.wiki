# git branch 전략

- master -  중심 branch
- 기능 구현 시 master branch 에서 새로운  branch 생성 
```
 → 새 branch 에 commit 하기 

 → 새 branch 를 origin 에 push 

 → PR 작성 (master ← new-branch)

 → 리뷰 반영 후 merge

 → merge 후 branch 삭제하기!

``` 
- 예시: `add-message-count`

# git commit 규칙

- 포멧 : `{prefix}: {변경 내용} (#{github 이슈번호})`
- 예시 : `feat: Dropbox 컨텐츠 연동 (#130)`
- prefix
    - 기능 추가/수정 : `feat`
    - 오류 수정 : `fix`
    - 잡다한 일 : `chore`
    - 문서화 : `doc`
    - 코드 리팩토링 : `refactor`

[좋은 git 커밋 메시지를 작성하기 위한 7가지 약속 : TOAST Meetup](https://meetup.toast.com/posts/106)

### Merge 커밋 형식
```
Reviewed by : 리뷰어
Close : 이슈 번호

// Example

Reviewed by : @raccoonback
Close : #10
```
