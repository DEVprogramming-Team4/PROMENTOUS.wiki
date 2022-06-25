# Commit Prefix

* Feat: 새로운 기능 추가
* Fix: 버그 수정
* Design: CSS 수정 등 사용자 UI 디자인 변경
* !BREAKING CHANGE: 커다란 API 변경
* !HOTFIX: 치명적인 버그 긴급 수정
* Style: 코드 포맷팅, 세미콜론 누락 등(기능적인 수정이 없는 경우)
* Refactor: 코드 리팩토링
* Comment: 주석 추가 및 수정
* Docs: 문서 수정
* Test: 테스트 추가, 테스트 리팩토링
* Chore: 빌드 테스트 업데이트, 패키지 매니저 설정 등 (직접적인 코드 변경은 아닌 여러 일들)
* Rename: 파일/폴더명 수정 또는 이동
* Remove: 파일 삭제

# Class name
* 페이지 파일 이름 3글자 + element 이름  ( ex. MentoListView.vue 의 클래스명이 card-title일 경우 -> men_card-title ) 
* 각자 css 파일 작성후 main.js 에서 import(추후 css 파일 통합)