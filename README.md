# east-nine.github.io

East-Nine 앱들이 함께 쓰는 웹 페이지입니다. main 브랜치에 올리면 https://east-nine.github.io 에 바로 공개됩니다.

## 구조

| 경로 | 내용 |
|---|---|
| `index.html` | 앱 목록 (공용) |
| `app-ads.txt` | AdMob 판매자 확인 (공용) |
| `<앱 이름>/index.html` | 앱 소개 |
| `<앱 이름>/privacy/index.html` | 개인정보처리방침 |

## 앱 추가하기

1. 영어 소문자로 앱 폴더를 만들고 `index.html`과 `privacy/index.html`을 넣습니다.
2. 최상위 `index.html`의 목록에 한 줄을 추가합니다.
3. 같은 AdMob 계정을 쓰면 `app-ads.txt`는 그대로 둡니다. 다른 광고 회사나 계정을 쓸 때만 줄을 추가합니다.

이미 공개한 주소는 앱과 스토어에 등록되어 있으니 폴더 이름을 바꾸지 마세요.
