# 터놓고의 Slack 연동 도입기 ([노션으로 보기](https://necessary-sundial-178.notion.site/Slack-2c182ce2d2524acb96617f86a379aee6))

## Why Slack?

우아한테크코스 - Level 3에 들어오면서 우리만의 프로젝트를 기획하고 구현해야했다. 우리 팀은 우테코에서  레벨마다하는 **면담**을 주제로 “면담 예약 서비스”인 터놓고를 기획했다. 

기존 면담을 이용하면서 불편했던 점을 손쉽게 이용하게 만드는 것이 목표였고 이 과정에서 회원 관리를 우테코에서 사용하는 Slack을 통해 관리하고자 했다.

## What is OAuth?

기존에 사용하던 Slack 계정(프로젝트에서 사용하는 우아한테크코스 Slack 워크스페이스)의 회원 정보를 통해 우리의 서비스인 터놓고에서 사용하기 위해서는 우선 OAuth에 대한 학습이 필요했다.
### OAuth - Open Authorization

> OAuth는 비밀번호 제공 없이 타 웹사이트의 자신의 정보에 대한 접근 권한을 부여할 수 있는 수단이며 개방형 표준이다.
>
[[자세히 보기](https://necessary-sundial-178.notion.site/OAuth-82b99a0e67b94eeab18632e0be6d2d56)]

## OAuth in 터놓고
[[자세히 보기](https://necessary-sundial-178.notion.site/Slack-OAuth-in-11ea6c1d586b473696831a3c684f2380)]
## What is OpenID?

OAuth를 도입하면서 우테코 크루인 리차드와 대화를 나누면서 발견한 개념이었다. 

접근하게된 계기는 OAuth를 사용하여 최소한의 Scope만 주어도 “유저가 포함된 워크스페이스의 전체 회원 정보 조회"를 할 수 있는 권한이 부여되었다. 

이 부분을 보면서 드는 고민이 들었다. 

1. 로그인/회원가입을 위해 Slack 소셜 로그인을 도입했는데 워크스페이스의 회원 정보를 조회해도 되는가?
2. 회원이 “왜 내 정보가 아닌 워크스페이스 전체를 가져가지?”라는 생각을 할 수 있지 않을까? 

위와 같은 고민을 했고 리차드의 도움으로 `OpenID`라는 개념에 대해서 알 수 있었다.

### OpenID  -  Open ID Connect

> Open ID 또한 인증을 위한 표준 프로토콜이며 HTTP를 사용한다는 부분에서 OAuth와 유사하다. (Open ID는 OAuth 2.0 기반 확장 인증 방식 표준)
> 

[[자세히 보기](https://necessary-sundial-178.notion.site/OAuth-82b99a0e67b94eeab18632e0be6d2d56)]

## OpenID in 터놓고

기본적인 구성은 OAuth 연동과 비슷하나 사용하는 URL, Scope, Token의 차이가 존재한다. 

[[자세히 보기](https://necessary-sundial-178.notion.site/Slack-OpenID-in-1891e98e7b4b4085afe0e329aa9ca885)]

## What is SSL?

Slack 소셜 로그인 기능을 구현하다보면 자연스럽게 마주하게된 개념이다.

Slack OAuth/OpenID 연동 과정에서 임시 발급 코드를 받는 RedirectURL을 등록하는 과정에서 해당 주소가 HTTPS로 등록되어있어야했다. 이 과정에서 SSL이란 키워드에 대해 학습하게 되었다.

[[자세히 보기](https://necessary-sundial-178.notion.site/HTTPS-SSL-ffe3daf44e6f485295515522d5538aaa)]

## Slack Alarm

터놓고의 주요기능 중 면담의 생성, 수정, 삭제와 같은 동작이 수행되었을 때 알림을 제공하는 서비스가 있다. 이 서비스를 사용하기 위해 Slack에서 알림을 보낼 수 있는 API를 찾아보았고 구현해보았다.

[[자세히 보기](https://necessary-sundial-178.notion.site/Slack-Alarm-c8ba5a7eabfc42c382025047dccd4c8b)]