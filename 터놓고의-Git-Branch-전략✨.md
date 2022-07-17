## 터놓고의 Git Branch 전략을 소개합니다.🖐🏻

터놓고는 `Git flow` 와 `Github flow` 의 전략에서 필요한 부분을 각색해서 사용하고 있어요. 

왜 그렇게 했는지, 배경을 설명드릴게요. 

<br>

## 현재 터놓고 팀 상황 🤔

저희 팀은 아래와 같은 상황에 놓여 있었어요. 

- 2주 마다 짧은 주기로 배포 (but `release` 는 아님)
- 협업이 처음이라서 다들 서툰 상태
- frontend + backend 가 같은 repository 에서 작업중
- 누가 어떤 작업 내역을 진행했는지 추적이 필요함
- `깃도 서툰 상태`

<br>

## 종합적으로, 모두가 깃 연습이 필요하다는 결론을 내렸어요. 

그리고 어떤 전략을 취해야 할 지 레퍼런스를 찾아보았는데,  대표적으로 Git flow 와 Github flow 가 눈에 들어왔어요. 

`Git flow 전략` 은 Branch 를 여러개 (main, dev, release,  hotfix, feature 나눠서 ) 형상관리를 하는 것이었고

`Github flow 전략` 은 `최소` Branch 를 사용하지만, 코드의 안정성을 위해 PR 이 추가된 형태이었어요.

<br>

## 터놓고 Git Branch 전략 구축 과정 - 🗣

위 두 가지 중 어떤 방법을 선택할까 고민하다가, 두 가지의 방법중 필요한 부분을 취해서 작업 하기로 했어요. 

첫 번째로 코드 유실을 막기 위해서 `Git flow 처럼 Branch 를 분리`하고, `코드의 신뢰도`를 높이기 위해서 `Github flow의 PR 제도`를 도입 하자! 가 현재 저희 터놓고 팀의 Git Branch 전략이 되었습니다. 조금 다른 것은 Git flow 처럼 Branch 가 여러개인 상황에서는 관리 비용이 들고, Branch 간 관계에도 신경 써야 하기 때문에 깃에 서툰 팀원들 에게는 적합하지 않다고 생각되어 `release` 계층은 제외하기로 했어요. 최종적으로 그림과 함께 저희팀의 형상관리 전략을 정리해 볼게요. 

---

<br>


## 터놓고 Git Branch 전략✨

- Feature, Develop, main Branch  3개로 운영 돼요.
- Feature 은 기능 단위를 개발할 때 생성 돼요
- 기능 개발 시작과 작업 중간에 develop 을 `fetch and rebase` 하여 develop 과 상태를 동기화 해요.
- 작업이 끝나면 develop 에 `PR` 을 보내요.
- Develop 에 Merge 전 동료들에게 `review` 를 받아요.
- review 가 완료되면 Develop에 `Squash and merge` 를 해요.
- 배포가 필요한 시점에는 Develop 을 `Main` 에 `Create Commit Merge` 를 해요. 

<br>

> ![스크린샷 2022-07-17 오후 5 06 25](https://user-images.githubusercontent.com/26570275/179389622-b1ee2ff4-fb44-4cb1-8354-8aab2ec9826f.png)

<br>

# 이렇게 터놓코 팀의 소중한 코드를 관리하고 있습니다. ♥️


## 참고 자료

- [커밋 히스토리를 예쁘게 단장하자](https://evan-moon.github.io/2019/08/30/commit-history-merge-strategy/)