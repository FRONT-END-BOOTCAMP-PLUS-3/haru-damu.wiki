쇼핑몰에서 가장 중요한 것은 아이템 카드 입니다. 가끔 사용하는 헤더의 아이콘들을 숨겨 유저의 사용성을 강화 하였습니다.

유저는 처음 접속하여 하루담은의 아이덴티티를 가진 헤더를 확인할 수 있습니다.
이때 스크롤이 발생해 100 이상의 움직임이 생긴다면, 헤더는 필요한 아이콘을 제외하고는 축소됩니다.

헤더는 모든 페이지에서 사용되기때문에 스크롤이 발생할 때 마다 이벤트를 발생합니다.
이를 막기 위해 y의 크기로 조건을 걸어 최소한의 이벤트를 발생하도록 개선하여 사용하고 있습니다.

![Feb-11-2025 22-58-53](https://github.com/user-attachments/assets/92d628d9-356a-4392-a3d5-2794ac9a1a55)

```typescript
const handleScroll = useCallback(() => {
  const HEADER_HEIGHT = 20; // 축소된 헤더 높이
  // .nav 클래스의 fixed 속성 때문에 20 설정
  const y = window.scrollY;

  if (y <= 100 - HEADER_HEIGHT) {
    setIsShrunk(false); // 스크롤이 맨 위 근처면 원래 크기로 복구
  } else if (y > 100) {
    setIsShrunk(true); // 100px 이상 스크롤 시 축소 유지
  }
}, [setIsShrunk]);

// useCallback을 사용해 handleScroll 함수 재생성을 방지하고 성능 최적화
```

## 1. 스크롤 이벤트 처리 (`handleScroll` 함수)

### 핵심 기능:
- 사용자가 스크롤을 내릴 때 헤더의 크기를 동적으로 변경합니다.
- 헤더 크기를 20px로 축소시키고, 스크롤 위치에 따라 헤더의 상태(`isShrunk`)를 변경하여 자연스러운 UI를 구현합니다.

### 스크롤 처리:
- 스크롤 위치가 `100px - HEADER_HEIGHT` 이하일 때는 헤더를 원래 크기로 복구하고, `100px` 이상이면 헤더를 축소된 상태로 유지합니다.

### 최적화:
- `useCallback`을 사용하여 `handleScroll` 함수가 불필요하게 재생성되지 않도록 최적화합니다.
- 의존성 배열에 `setIsShrunk`를 넣어 상태 변경 함수만 변경될 때만 함수가 새로 생성되게 하여 성능을 향상시킵니다.

## 2. 헤더 스타일링 (CSS)

```css
header {
  position: relative; /* 기본적인 상대 위치 지정 */
  z-index: 999; /* 다른 요소들 위로 헤더를 올리기 위해 z-index 설정 */
}
```

### 핵심 기능:
- 헤더에 `position: relative`를 적용하여 기본적인 레이아웃 흐름에 맞춰 배치합니다.
- `z-index: 999`를 설정하여 다른 요소들 위에 헤더가 표시되도록 만듭니다. 특히 `position: fixed`나 `absolute`와 같은 특성이 적용된 요소들이 있을 때 유용합니다.
