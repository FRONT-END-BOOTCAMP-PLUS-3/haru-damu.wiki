## Git Convention

### 형식
```
Prefix : Commit message (한글) #이슈번호
```

|||
|----|-----|
|**feat**| 새로운 기능 추가 |
|**fix** | 버그 수정 |
|**docs** | 문서 수정 |
|**style** | 코드 formatting, 세미콜론 누락, 코드 자체의 변경이 없는 경우 |
|**refactor**| 코드 리팩토링 |
|**test**   | 테스트 코드, 리팩토링 테스트 코드 추가|
|**chore**   | 패키지 매니저 수정, 그 외 기타 수정 ex) .gitignore|
|**design**  | CSS 등 사용자 UI 디자인 변경 |
|**comment**  | 필요한 주석 추가 및 변경 |
|**rename** | 파일 또는 폴더 명을 수정하거나 옮기는 작업만인 경우 |
|**remove**  | 파일을 삭제하는 작업만 수행한 경우 |
|**!BREAKING CHANGE** | 커다란 API 변경의 경우 |
|**!HOTFIX**  | 급하게 치명적인 버그를 고쳐야 하는 경우 |

### 규칙
1. 깃허브 프로젝트를 칸반을 통해 태스크 관리 -> 이슈 번호 획득
2. PR을 통해 dev branch로 2인 이상 리뷰 후 머지
3. PR 시 작업 내용과 사진 업로드
    ```
        ## 이슈 제목 + #이슈번호

        ### 작업 내용
        ----
        - 홈페이지 뷰를 구성하였습니다.
        - 뷰를 구성하는 과정에서 컴포넌트가 깨지는 문제가 있어 ~~을 ~~하였습니다.
        - ㅇㅇㅇ라이브러리를 사용하였습니다. 해당 라이브러리는 ~~~ 이유로 선택하였습니다.
        
        ### 변경 사항
        ----
        - `변경 전 컴포넌트명` -> `변경 후 컴포넌트명` 으로 변경
        - 파일 이동 관련

        ### 도움이 필요한 사항
        ----
        - ㅇㅇ에 대한 문제가 있습니다.
        - ㅇㅇ에 대해 의사결정이 필요합니다.

        ### 작업 사진 (뷰 변경이나 기능 시)
        ---
        -[이미지명](이미지 주소) //이미지 드래그 드랍 시 자동으로 생성 됨
    ```
4. 작은 이슈라도 모두 기록하는 습관 가지기 (추후 좋음...)

## Code Convention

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
