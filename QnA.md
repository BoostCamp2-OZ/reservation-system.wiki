* #### React, Angular가 각광 받는 이유? React에서의 특징중에 한가지인 `virtual dom`이 동작하는 원리 및 이점?
* #### Http1.1과 Http2.0으로 넘어오면서 차이점?
* #### Optimizing Images는 보통 어떠한 방법으로 이루어지는지나요?
    * images를 upload할 경우 Images를 Optimizing하는 전용 서버를 따로 두나요?
    * 전용 images Optimizing하는 라이브러리나, 어떤 전용 툴이 있나요?
    * 실무에서는 어떠한 방법으로 Images를 압축하나요?
    * 비손실과 손실 압축을 하는 경우 무슨 기준으로 나누어 지나요? ( 동영상이나 사진을 Optimizing 할 때에 기준이 따로 나뉘나요? )

* #### CDN을 이용하여 얻는 이점은 어떤 것이 있나요?
* #### CRP (Critical Rendering Path) 
    * 주요 리소스 개수 최소화: 리소스 제거, 다운로드 지연, 비동기로 표시 등.
    * 주요 바이트 수를 최적화하여 다운로드 시간 절약(왕복 횟수).
    * 남은 주요 리소스를 로드하는 순서 최적화: 최대한 빨리 모든 주요 자산을 다운로드하여 주요 경로 길이 단축.
    * 위와 같은 최적화하는 방법중에 하나로 제시되어있는 것을 봤는데요, Progresive Rendering에서의 script의 lazy-loading이나 페이지당 최소화하는 리소스들을 로딩하는 방법이 궁금합니다. 저희가 진행했던 reservation-service 프로젝트에서 적용 할 수 있는 방법이 있을까요?
* #### Gzip Compression Level은 어느정도가 적당한 것인가요?
* #### 하드웨어 가속을 사용하면 좋은 이점이 어떤 것이 있을까요? 하드웨어 가속을 무분별하게 사용하면 오히려 해가된다고 하는데, 정확하게 어떤 부분에서 해가 되는 것인가요? (eg.Component Flicking Component에서 Hardware acceleration 옵션을 끄고 켤 수 있는것을 봤습니다)

* #### `<script src="app.js" async></script>`와 같이 async 키워드를 스크립트 태그에 추가하면, 스크립트가 사용 가능해질 때까지 기다리는 동안 DOM 생성을 차단하지 말라고 브라우저에 지시하여 성능이 크게 향상된다고 알고 있는데요. `async` 키워드를 쓰는 경우와 쓰지말아야 하는 경우가 있나요?