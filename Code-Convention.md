### 폴더 및 변수명
- 폴더명 : Snake-case
- 변수명 : Camel-case
- 컴포넌트명 : Pascal-case

### 타입 별칭
- props 값 interface -> 별칭 : ComponentProps
- 외의 값들은 type으로 설정 -> 별칭 : TType

### style 클래스명은 [BEM (Block, Element, Modifier)](https://velog.io/@jspp120/CSS-%EB%84%A4%EC%9D%B4%EB%B0%8D-%EA%B7%9C%EC%B9%99-BEM) 방식 사용

```javascript
container__loginBox__button
```

**BEM의 장점**
- 목적과 기능을 명확히 전달한다.
- 요소의 구조를 효율적으로 전달한다.
- css 명시도를 항상 낮은 수준으로 유지하기 때문에 구체성으로 인한 코드의 길어짐을 방지할 수 있다.

### 함수 선언

- 컴포넌트 선언 : functional 선언 / `export default function Component`
- 이벤트 핸들러 : event명+Handler / `onclickHandler`
- 함수 선언 위치 : 상태 > 핸들러 > useEffect 순서