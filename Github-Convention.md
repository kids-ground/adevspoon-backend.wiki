Branch 전략  
![adevspoon-automation](https://github.com/kids-ground/adevspoon-backend/assets/52196792/957ffd4d-9daa-499f-91e7-d68e2be5dca6)

## Issue
- `feature` : 새로운 기능 추가
- `bugfix` : 버그 수정
- `hotfix` : 긴급 수정
- `refactoring` : 리팩토링

<br />

## Commit
- `{깃모지} 메세지` : Gitmoji 기반 메시지 작성

<br />

## Branch
- `release/api-v*.*.*` : 배포 전 dev 테스트용 브랜치
- `develop` : 기준 브랜치
- `feat/#{iusseNo}` : (기능 개발)  
- `bugfix/#{issueNo}` : (버그 수정)
- `hotfix/{tag}+{fixNo}` : (긴급 수정) tag 기준으로 생성, 배포 버전에서 발생한 문제 수정

<br />

## Pull Request 
PR Template 기반으로 작성
- 제목 - `Feat/#{issueNo}. 내용`
- 본문
  - Issue : `close #issue번호`로 이슈 연결시키기
  - Summary : 기능/버그/배포 요약
  - Description : 설명이 필요한 부분. 추가적인 정보
