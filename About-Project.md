
## 프로젝트 폴더 구조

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
 ┃ ┣ components // 페이지에서만 사용하는 컴포넌트
 ┃ ┗ page.tsx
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

## 상세 기능

### MVP

- 메인페이지 (home)
    - 상품 리스트
        - 카테고리
        - 검색
- 판매업체 관련 (store)
    - 판매자가 판매업체 정보 등록
    - 판매자가 판매업체 정보 수정
    - 판매자가 판매업체 삭제
- 사용자 관련 (user)
    - image
        - 소셜 로그인을 통해 받은 이미지 링크 사용
    - 인증 (auth)
        - 사용자가 회원가입
        - 사용자가 로그인
        - 사용자가 로그아웃
    - 마이페이지 (mypage)
        - 사용자가 사용자 정보 수정
        - 사용자가 건강 정보 등록
        - 사용자가 건강 정보 수정
        - 등록한 리뷰 목록
        - 사용자가 탈퇴
- 상품 (item)
    - 판매자가 상품 등록
    - 판매자가 상품 수정
    - 판매자가 상품 삭제
    - 사용자가 상품 조회
    - 사용자가 상품 상세 조회
        - 영양성분 그래프 조회
- 장바구니 (cart)
    - 사용자가 장바구니에 상품 담기
    - 사용자가 장바구니에서 제거
    - 사용자가 장바구니 내에서 수량 제어
    - 사용자가 한끼 성분 확인
        - 칼로리 기준 식단 필터 *(default : 한끼 / optional : 하루, 일주일 등)*
- 주문 (order)
    - 사용자가 장바구니에 있는 물건 구매
    - 사용자가 주문 상세 내용 확인
    - 판매자가 주문 상세 내용 확인
    - 사용자가 주문 현황 수정
        - 주문 취소
    - 판매자가 주문 현황 수정
        - 배송 현황
        - 품절 여부
        - 주문 취소
- 결제 (payments)
    - 사용자가 주문 한 총 금액 결제
    - 판매자가 결제 된 금액 취소

- 모든 삭제는 논리삭제(soft delete)로 진행

### Advanced

- 찜 (pick)
    - 사용자가 상품을 찜하기
    - 사용자가 찜목록 보기
    - 사용자가 찜목록에서 아이템 제거하기
- 리뷰 (review)
    - 사용자가 구매한 상품에 리뷰 등록
    - 사용자가 구매한 상품에 리뷰 수정
    - 사용자가 구매한 상품에 리뷰 삭제

## 와이어프레임

[*하루 담은* 피그마 바로가기](https://www.figma.com/design/CCK5FSc2nCQPCVbTAL0WOf/%ED%95%98%EB%A3%A8%EB%8B%B4%EC%9D%80?node-id=0-1&p=f&t=eIUv1jxJbkRsSjay-0)

팀원들이 동일한 컴포넌트를 활용하여 와이어 프레임 작업을 해 디자인 시스템이 체계적으로 관리되고, 협업을 원할하게 진행하였습니다.

![와이어프레임](https://github.com/user-attachments/assets/8874503d-0b50-4a42-87a7-4a0d19c213e9)


## ERD

이커머스의 많은 정보를 저장하면서도, 너무 깊이가 생겨 많은 테이블 조인이 발생 않는 것을 고려하여 데이터 구조를 설계하였습니다.

![ERD](https://github.com/user-attachments/assets/1a3cdba8-f326-4fc1-b009-81a8dfae00f6)