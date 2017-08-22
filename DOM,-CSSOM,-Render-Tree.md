# Critical Rendering Path

브라우저가 HTML, CSS, Javascript를 화면에 실제 픽셀로 변환하는 단계의 순서이다. 
그 경로를 최적화 할 수 있다면, 웹성능을 향상 시킬 수 있다.
(이상적인 속도 초당 60 프레임)

## Constructing the Object Model
![full-processing](https://github.com/BoostCamp2-OZ/reservation-system/blob/B_OZ/etc/full-process.png)
[Constructing the Object Model](https://developers.google.com/web/fundamentals/performance/critical-rendering-path/constructing-the-object-model?hl=ko)

브라우저가 페이지를 렌더링하려면 먼저 DOM 및 CSSOM트리를 생성해야한다. 따라서, HTML및 CSS를 가능한 빨리 브라우저에 제공해야한다.

* HTML마크업 -> DOM으로 변환(Document Object Model)
* CSS 마크업 -> CSSOM으로 변환 (CSS Object Model)

DOM과 CCSOM은 서로 독립적인 데이터 구조이다.  

Chrome DevTools Performance를 사용해서 DOM, CSSOM 생성, 처리 비용을 수집, 점검 할 수 있다.  

## DOM Tree

```html
<html>
  <head>
    <meta name="viewport" content="width=device-width,initial-scale=1">
    <link href="style.css" rel="stylesheet">
    <title>Critical Path</title>
  </head>
  <body>
    <p>Hello <span>web performance</span> students!</p>
    <div><img src="awesome-photo.jpg"></div>
  </body>
</html>
```

이 html를 브라우저가 어떻게 처리할까?

![dom-tree](https://github.com/BoostCamp2-OZ/reservation-system/blob/B_OZ/etc/dom-tree.png)

```
바이트 -> 문자 -> 토큰 -> 노드 -> 객체 모델
```

1. 변환
    - 브라우저가 HTML의 원시 바이트를 디스크나 네트워크에서 읽어와서, 해당 파일에 대해 지정된 인코딩(UTR-8)에 따라 개별 문자로 변환(Characters)
2. 토큰화
    - 이렇게 변환된 문자열을 W3C HTML5표준에 따라 고유 토큰으로 변환함('<html>' 등의 태그들..)
    - 각 토큰은 특별한 의미와 고유한 규칙을 가진다.
3. 렉싱
    - 방출된 토큰은 해당 속성 및 규칙을 정의하는 '객체'로 변환된다.
4. DOM 생성
    - 마지막으로 Html마크업이 여러 태그 간의 관계를 정의하기 때문에 생성된 객체는 트리 구조로 연결된다.
    - 트리 데이터 구조에는 원래 마크업에 정의된 상위-하위관계도 포함된다.
    - 즉, HTML 객체는 body객체의 상위고, body는 paragraph객체(\<p\>)의 상위이다.

이렇게 만들어진 DOM은 브라우저가 페이지를 처리할때 사용된다.

브라우저는 HTML 마크업을 처리할 때마다 위의 모든 단계를 수행한다.

(바이트->문자변환->토큰식별->노드변환->DOM트리 구축)

HTML 마크업 처리는 HTML이 많은 경우에 약간의 시간이 걸릴 수 있다. 

__애니메이션을 처리하거나, 대량의 HTML을 처리하게 되면 병목 현상이 쉽게 발생할 수 있다__

## CSSOM(CSS Object Model)

브라우저는 DOM을 성생하는 동안 외부 CSS스타일시트(.css)를 참조한다. 

> 기본적으로 CSS는 `렌더링 차단 리소스`입니다.
> 즉, CSSOM이 생성될 때까지 브라우저는 처리되는 모든 콘텐츠를 렌더링하지 않습니다.
> 그렇기 때문에 최초 렌더링에 걸리는 시간을 최적화하려면 클라이언트에 `최대한 빠르게` 다운로드되어야 합니다.

* 마지막으로, '렌더링 차단'은 브라우저가 해당 리소스에 대해 페이지의 초기 렌더링을 보류해야 하는지 여부만 나타냅니다.
* 어느 경우든지, 비차단 리소스의 우선순위가 낮더라도 브라우저가 여전히 CSS 자산을 다운로드합니다.

### Render-Blocking CSS 해결

`media` 쿼리를 이용해서 `렌더링을 차단하지 않게 설정` 할수 있다.
예를 들면, 다음과 같은 예제를 봤을 때
```html
<link href="style.css"    rel="stylesheet">
<link href="style.css"    rel="stylesheet" media="all">
<link href="portrait.css" rel="stylesheet" media="orientation:portrait">
<link href="print.css"    rel="stylesheet" media="print">
```
1번은 기본 css로딩을하므로 `render-blocking css`이다.
2번은 media query가 "all"이므로 1번과 동일하게 작동하므로 `render-blocking css`이다.
3번과 4번은 media query가 `특정한 상황`에 제한되는 조건을 가지므로 브라우저에서는 `초기에 렌더링 될 때에` 이를 `non-blocking css`로 인식하게 된다.

더 많은 Media queries를 보려면 [여기](https://developer.mozilla.org/ko/docs/Web/Guide/CSS/Media_queries)를 클릭!

### 동작 방식
* 파서가 토큰들을 노드로 바꾼다.
* DOM Tree가 구성되는 과정과 비슷하지만 종속적인 규칙 때문에 약간의 차이점이 있다. 
* CSS 트리를 부분적으로 점진적으로 사용할 수 없다.
* 모든 CSS를 처리할 때까지 모든 렌더링을 중단한다.

페이지를 렌더링하는데 이 리소스가 필요할 것이라고 판단하면 브라우저는 이 리소스에 대한 요청을 즉시 발송하고, 요청 결과로 아래와 같은 콘텐츠가 반환된다.

```css
body { font-size: 16px }
p { font-weight: bold }
span { color: red }
p span { display: none }
img { float: right }
```

![cssom-tree](https://github.com/BoostCamp2-OZ/reservation-system/blob/B_OZ/etc/cssom-tree.png)

HTML 마크업 내에 인라인 스타일로 선언할 수 있지만 별도의 CSS파일로 처리할 수 있다.
---이는 디자이너는 CSS를, 개발자는 HTML에 집중 할 수 있게해준다.~~

HTML처럼 CSS는 브라우저가 이해하고 처리할 수 있는 형식으로 변환되어야한다. 따라서 HTML 대신 CSS에 대해서 HTML프로세스를 반복한다.

![cssom-construction](https://github.com/BoostCamp2-OZ/reservation-system/blob/B_OZ/etc/cssom-construction.png)

### 왜 CSSOM이 트리구조를 가질까?

페이지에 있는 객체의 최종 스타일을 계산할 때 브라우저는 더욱 규체적인 규칙을 적용하는 방식으로 즉, **하향식**으로 규칙을 적용해서 계산된 스타일을 재귀적으로 세분화한다.
(ex) body요소의 하위 경우 모든 body 스타일 적용...)

css처리 시간 - Dev Tool에서 `Recalculate Style` 이벤트에서 확인가능

# Render-Tree Construction, Layout and Paint
[Render-Tree Construction, Layout and Paint](https://developers.google.com/web/fundamentals/performance/critical-rendering-path/render-tree-construction?hl=ko)

## Render Tree
Render Tree
1. 브라우저가 DOM 및 CSSOM을 Render Tree에 결합한다. <br/> 이 트리는 페이지에 표시되는 모든 DOM 콘텐츠와 각 노드에 대한 모든 CSSOM스타일 정보를 캡처한다.
2. 표시되는 각 요소의 레이아웃을 계산하는데 사용된다.
3. 픽셀을 화면에 렌더링하는 페인트 프로세스에 대한 입력으로 처리된다.

최적의 렌더링 성능을 얻기위해서는 이 단계에서의 최적화가 중요!

DOM과 CSSOM트리는 서로 독립적인 객체이다. 이 두 가지를 병합하여 브라우저가 화면에 픽셀을 렌더링 하도록 하려면 어떻게 해야할까?
```
1. CSSOM과 DOM트리를 결합하여 Render Tree를 형성한다.
2. 렌더링 트리에는 페이지를 렌더링 하는데 필요한 노드만 포함된다.
3. 레이아웃은 각 객체의 정확한 위치 및 크기를 계산한다.
4. 마지막 단계는 최종 렌더링 트리에서 수행되는 페인트이며, 픽셀을 화면에 렌더링한다.
```
![render-tree-construction](https://github.com/BoostCamp2-OZ/reservation-system/blob/B_OZ/etc/render-tree-construction.png)
__페이지 렌더링에 필요한 노드만 포함됨을 볼 수 있다__

### 렌더링 트리 생성 순서
1. DOM 트리의 루트에서 시작해서 표시되는 노드 각각을 트래버스 한다.(지나간다.)
    - 일반 노드는 표시 되지 않는며(<script>,<meta> 등..),<br/>
    렌더링된 출력에 반영되지 않으므로 생략된다.
    - 일부 노드는 CSS를 통해 숨겨지며, 렌더링 트리에서도 생략된다. <br/>
    (위에 예시에서 span 노드는 display:none속성에 의해서 렌더링 트리에서 생략된다.)
2. 표시된 각 노드에 대해 적절하게 일치는 CSSOM 규칙을 찾아 적용
3. 표시된 노드를 콘텐츠 및 계산된 스타일과 함께 내보낸다.

참고
```
visiblity:hidden
: 요소가 보이지 않게한다. (레이아웃 공간 차지함, 비어 있는 상자로 렌더링됨)
display:none
: 요소가 보이지 않게 하고, 레이아웃에 포함되지도 않도록 렌더링 트리에서 요소를 완전히 제거
```

최종 출력은 화면에 표시되는 모든 노드의 콘텐츠 밒 스타일 정보를 모두 포함하는 렌더링 트리이다. 

렌더링 트리를 만들면서 표시할 노드와, 해당 노드에 스타일을 계산했다. 그러나 기기의 *뷰포트*내에서 이러한 노드의 정확한 위치와 크기는 계산되지 않았다. -> 이것을 하는 단계가 **레이아웃**단계이다. (경우에 따라 리플로우라고도 한다)

## Layout

지금까지의 과정은 기기의 뷰포트 내에서 이러한 노드의 정확한 위치와 크기를 계산하지는 않았습니다.
이것이 바로 `레이아웃` 단계이며, 경우에 따라 `Reflow`라고도 합니다.
페이지에서 각 객체의 정확한 크기와 위치를 파악하기위해서 브라우저는 렌더링 트리의 루트에서 시작해서 렌더링 트리를 탐색한다.

```html
<html>
  <head>
    <meta name="viewport" content="width=device-width,initial-scale=1">
    <title>Critial Path: Hello world!</title>
  </head>
  <body>
    <div style="width: 50%">
      <div style="width: 50%">Hello world!</div>
    </div>
  </body>
</html>
```

![layout-viewport](https://github.com/BoostCamp2-OZ/reservation-system/blob/B_OZ/etc/layout-viewport.png)

위 페이지의 본문에는 `두 가지 중첩된 div`가 포함되어 있습니다. `첫 번째(상위) div`는 노드의 표시 크기를 뷰포트 너비의 50%로 설정하며,
상위 div에 포함된 `두 번째 div`는 해당 너비를 상위 항목 너비의 50%(즉, 뷰포트 너비의 25%)로 설정합니다.

레이아웃 프로세스에서는 뷰포트 내에서 각 요소의 정확한 위치와 크기를 정확하게 캡처한 **상자 모델**이 출력된다.
모든 상대적인 측정값은 화면에 절대적인 필셀로 변환된다.

> 그렇다면 ViewPort가 변경되는것에 대한 성능변화가 있을까?

스타일이나 레이어를 변경해서 렌더 트리를 업데이트 할 때마다 레이아웃 단계를 재시행할 가능성이 크다!
내용을 추가하거나, 스타일이 변경이 일어나면서 레이아웃 단계를 몇번더 거치는 상황이 있을 수 있다.

> 그렇다면 해결방법은 ?
  
* 사이트마다 다르다. 보통은 업데이트를 한번에 처리하는 방식으로 해결한다. 

## Paint

마지막으로, 이제 표시되는 노드와 해당 노드의 계산된 스타일 및 기하학적 형태에 대해 파악했으므로, 렌더링 트리의 각 노드를 화면의 실제 픽셀로 변환하는 마지막 단계로 이러한 정보를 전달할 수 있습니다. 이 단계를 흔히 '페인팅' 또는 '래스터화'라고 합니다.

* Layout Event : 타임라인에서 렌더링 트리 생성, 위치 및 크기 계산을 캡쳐한다. 
* Pain, Paint Setup Event : 브라우저는 해당 이벤트를 발생시켜 렌더링 트리를 화면에 픽셀로 변환한다.


렌더링 트리생성, 레이아웃, 페인트 수행하는 필요한 시간은 문서의 크기, 스타일, 기기에 따라 달라진다.<br/>
즉, 
문서가 클수록 브라우저가 수행할 작업 많아짐
스타일 복잡할수록 Paint 시간 늘어남

### 브라우저 화면 렌더링 단계 정리
1. HTML 마크업을 처리하고 DOM 트리를 빌드합니다.
2. CSS 마크업을 처리하고 CSSOM 트리를 빌드합니다.
3. DOM 및 CSSOM을 결합하여 렌더링 트리를 형성합니다.
4. 렌더링 트리에서 레이아웃을 실행하여 각 노드의 기하학적 형태를 계산합니다.
5. 개별 노드를 화면에 페인트합니다.

DOM또는 CSSOM이 수정된 경우, 화면을 다시 렌더링할 필요가 있는 픽셀을 파악하기 위해서는 이 프로세스 작업을 다시 반복해야한다!

Critical Redering Path 최적화 작업은 이 단계를 수행할때 걸리는 시간 최소화하는 프로세스이다. 
1. 콘텐츠를 가능한 빨리 렌더링
2. 초기 렌더링 후 화면 업데이 사이의 시간 줄인다. (대화형 콘텐츠의 새로고침 속도 높일수있음)


### 최근에 나온 성능 측정 도구로는 `lighthouse`가 있다. `lighthouse`에서 제공하는 `Best Practices`를 살펴보고, 이에 대한 정리가 필요하다.

### QnA) `점진적 HTML 전송?`이란? 어떠한 방식으로 이루어 지는가?
### QnA) `ViewPort`가 변경 될 시 Layout의 업데이트를 한번에 처리하는 방식은 정확히 어떤 방식으로 처리를 하는 것인가?
### QnA) 렌더링 방해 스크립트를 어떠한 방법으로 제거하는지, 비동기 스크립트를 수행하는 방법?
### QnA) Javascript가 랜더링 파이프라인에 어떻게 영향을 미치는가?