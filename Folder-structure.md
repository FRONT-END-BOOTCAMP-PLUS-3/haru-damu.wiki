**Clean 아키텍처 구조에 맞게 적용하기**

유지보수성을 높여 코드 수정과 기능 추가를 효율적으로 만들고 확장성을 통해 새로운 기능 추가 시 기존 코드에 미치는 영향을 최소화하며 재사용성을 강화하여 코드의 반복을 줄이고 효율성을 높입니다.

``` javascript
HARU-DAMU
 ┣ .vscode
 ┃ ┗ settings.json // 프로젝트 공통 vscode 설정, 익스텐션
 ┣ app
 ┃ ┣ (auth)
 ┃ ┣ store
 ┃ ┣ Folder
 ┃ ┃ ┣ components // 페이지에서만 사용하는 컴포넌트
 ┃ ┃ ┗ page.tsx
 ┃ ┣ global-error.tsx
 ┃ ┣ layout.tsx
 ┃ ┣ not-found.tsx
 ┃ ┗ page.tsx
 ┣ application
 ┃ ┗ usecases   // 비지니스 로직을 관리
 ┣ components  // 공통 컴포넌트
 ┣ constants   // 공통상수
 ┣ domain
 ┃ ┣ entities   // database의 entity type 정의
 ┃ ┗ repositories // repository에서 사용하는 type 정의
 ┣ infrastructure
 ┃ ┗ repositories   // database와 데이터 통신
 ┣ public
 ┣ hooks
 ┣ stores
 ┣ styles
 ┣ utils
```

```typescript
// 프론트와 만나는 부분
application / usecases / [service] / dto / **_dto.ts
application / usecases / [service] / **_usecase.ts

// infrastructure / repositories 의 interface만 정의
domain / entities / **.ts 
domain / repositories / **_repository.ts 

// 실제 DB의 쿼리문 작성
infrastructure / repositories / sb_**repository.ts
```