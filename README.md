# Momentum · 브라우저에 남는 나만의 시작 화면

노마드 코더 · [바닐라 JS로 크롬 앱 만들기](https://nomadcoders.co/javascript-for-beginners) · [momentum](https://github.com/bioroid17-nomad/momentum) · [변경 이력](https://github.com/bioroid17-nomad/momentum/commits/main/)

현재 시각, 이름을 넣은 인사말, 할 일 목록과 날씨를 한 화면에 표시합니다. 새로고침 뒤에도 유지할 값과 페이지를 열 때 새로 계산하는 값을 구분하는 실습입니다.

**JavaScript · DOM · localStorage · Geolocation**

**브랜치**  
[main](https://github.com/bioroid17-nomad/momentum/tree/main) 기본 코드 · [gh-pages](https://github.com/bioroid17-nomad/momentum/tree/gh-pages) GitHub Pages 배포용 브랜치

## 주요 학습 내용

| 주제               | 학습과 적용                                                                                                                      | 실습 시점                                                                                         |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| JavaScript와 DOM   | 함수, 배열과 객체를 바탕으로 폼 제출을 가로채고 입력한 이름을 저장합니다. 페이지를 다시 열면 저장된 값에 따라 인사말을 그립니다. | [코드](https://github.com/bioroid17-nomad/momentum/tree/fe68903895de703f5b88ac986e49567648b5d251) |
| 시간과 무작위 선택 | 현재 시각을 주기적으로 갱신하고 `padStart`로 한 자리 숫자를 맞춥니다. 명언과 배경은 목록에서 무작위로 선택합니다.                | [코드](https://github.com/bioroid17-nomad/momentum/tree/115584522230dbdd88e27cb7cc1b1ddb53ed8043) |
| 할 일 목록         | 입력값과 ID를 함께 저장합니다. 삭제할 때는 해당 항목을 화면과 배열에서 제거한 뒤 남은 목록을 다시 직렬화합니다.                  | [코드](https://github.com/bioroid17-nomad/momentum/tree/50959c554a4adbd4cbc41899bdbba493771067d0) |
| 위치와 날씨        | Geolocation의 성공·실패 처리를 나누고 좌표로 날씨 API를 호출합니다. 이름과 할 일은 위치 정보와 독립적으로 유지됩니다.            | [코드](https://github.com/bioroid17-nomad/momentum/tree/76e85705ce492dee4383bacf993a504c0e9a592a) |

## 데이터가 머무는 곳

| 구분         | 구현 내용                                                                                                                                                                                                                                                                                                          |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 이름과 할 일 | [`js/greetings.js`](https://github.com/bioroid17-nomad/momentum/blob/main/js/greetings.js)와 [`js/todo.js`](https://github.com/bioroid17-nomad/momentum/blob/main/js/todo.js)가 `username`, `todos`를 브라우저 저장소에 기록합니다.                                                                                |
| 시계와 배경  | [`js/clock.js`](https://github.com/bioroid17-nomad/momentum/blob/main/js/clock.js)는 시간을 갱신하고 [`js/background.js`](https://github.com/bioroid17-nomad/momentum/blob/main/js/background.js)와 [`js/quotes.js`](https://github.com/bioroid17-nomad/momentum/blob/main/js/quotes.js)는 시작 화면을 구성합니다. |
| 날씨         | [`js/weather.js`](https://github.com/bioroid17-nomad/momentum/blob/main/js/weather.js)가 위치 권한을 요청하고 좌표로 OpenWeather의 날씨와 기온을 조회합니다.                                                                                                                                                       |

## 로컬에서 열기

Python 3가 설치되어 있다면 저장소 루트에서 아래 명령을 실행하고 [시작 화면](http://localhost:8000/)을 엽니다. 별도 빌드 과정은 없습니다.

```bash
python -m http.server 8000 --bind 127.0.0.1
```

## 동작 확인

같은 이름의 할 일을 두 개 추가한 뒤 하나만 지우고 새로고침해 보세요. 남은 항목과 이름이 복원되는지 확인합니다. 날씨에는 위치 권한과 유효한 API 키가 필요합니다. 공개 배포 시 키를 브라우저 코드에 넣지 말고 서버에서 요청을 처리하세요.
