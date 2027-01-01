<div align="center">

<a href="https://seungbeenyoo.github.io/Cano-survey/"><img src="docs/hero.png" width="100%" alt="카노. 3분 설문하면 붕어빵 1개 무료! 하루 선착순 100명"></a>

<a href="https://seungbeenyoo.github.io/Cano-survey/"><img src="docs/btn-survey.png" width="215" alt="설문하고 붕어빵 받기"></a>&nbsp;
<a href="https://seungbeenyoo.github.io/Cano-homepage/"><img src="docs/btn-home.png" width="160" alt="카노 홈페이지"></a>

카드·멤버십 혜택을 챙겨 주는 앱 <b>카노(Cano)</b>를 만들기 위한 소비자 설문입니다.<br>
설문에 참여하면 붕어빵 1개를 받을 수 있는 쿠폰이 나옵니다.

</div>

<br>

<img src="docs/how.png" width="100%" alt="이렇게 받아요. 1 QR 찍기, 2 설문하기, 3 쿠폰 받기, 4 붕어빵 받기">

<br>

<img src="docs/coupon.png" width="100%" alt="쿠폰은 한 번만 쓸 수 있어요. 새로고침해도 같은 번호, 받은 날에만 사용, 사용하면 바로 회색 도장, 번호는 날마다 001번부터">

## 참여 안내

| | |
| --- | --- |
| **운영 시간** | 오후 2시 ~ 7시 |
| **수량** | 하루 선착순 100명, 1인 1개 |
| **쿠폰 사용** | 받은 날, 행사 중인 붕어빵 가게에서만 |
| **개인정보** | 설문은 익명입니다. 연락처는 원하는 분만 남깁니다. |

> 쿠폰은 **행사 가게 앞에서 바로 쓸 수 있을 때** 받아 주세요. 먼 곳에서 받으면 다른 분이 받을 붕어빵이 줄어들어요.

## 작동 방식

```mermaid
flowchart LR
  A[QR 찍기] --> B[설문 제출]
  B --> C{남은 수량이<br>있나요?}
  C -- 네 --> D[쿠폰 번호 발급]
  C -- 아니요 --> E[마감 안내]
  D --> F[가게에서 사용 완료]
  F --> G[시간 기록, 자동 정산]
```

- 여러 명이 동시에 제출해도 번호가 겹치지 않습니다.
- 쿠폰 주소는 추측할 수 없는 값이라 번호만으로 남의 쿠폰을 열 수 없습니다.
- 수량, 유효기간, 중복 사용은 모두 서버에서 확인합니다.

<details>
<summary><b>만든 방법</b></summary>

<br>

| 부분 | 사용한 것 |
| --- | --- |
| 설문과 쿠폰 화면 | GitHub Pages (HTML, CSS, JavaScript) |
| 쿠폰 발급과 정산 | Google Apps Script |
| 응답 저장 | Google Sheets |

```
├── index.html    설문과 쿠폰 화면
├── owner.html    정산 화면 (비밀 주소가 있어야 내용이 보임)
├── icon/         홈 화면 아이콘
├── img/          설문에 나오는 예시 그림
├── docs/         README에 쓰는 이미지
└── README.md
```

설문 응답과 비밀값은 이 저장소에 없습니다.

</details>

---

<sub>© 2027 카노(Cano). 로고, 캐릭터, 문구를 허락 없이 사용할 수 없습니다. 문의 <a href="mailto:canotech@naver.com">canotech@naver.com</a></sub>
