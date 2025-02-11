쇼핑몰에서 가장 중요한 것은 아이템 카드 입니다. 가끔 사용하는 헤더의 아이콘들을 숨겨 유저의 사용성을 강화 하였습니다.

유저는 처음 접속하여 하루담은의 아이덴티티를 가진 헤더를 확인할 수 있습니다.
이때 스크롤이 발생해 100 이상의 움직임이 생긴다면, 헤더는 필요한 아이콘을 제외하고는 축소됩니다.

헤더는 모든 페이지에서 사용되기때문에 스크롤이 발생할 때 마다 이벤트를 발생합니다.
이를 막기 위해 y의 크기로 조건을 걸어 최소한의 이벤트를 발생하도록 개선하여 사용하고 있습니다.

![Feb-11-2025 22-58-53](https://github.com/user-attachments/assets/92d628d9-356a-4392-a3d5-2794ac9a1a55)

```typescript
  const handleScroll = useCallback(() => {
    const y = window.scrollY;

    if (y > 200) return;

    setIsShrunk(y > 100);
  }, []);

  useEffect(() => {
    window.addEventListener("scroll", handleScroll);
    return () => window.removeEventListener("scroll", handleScroll);
  }, [handleScroll]);
```