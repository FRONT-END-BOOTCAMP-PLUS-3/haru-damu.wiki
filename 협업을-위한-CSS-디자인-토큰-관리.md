### **협업을 위한 CSS 디자인 토큰의 중요성**

저희는 협업이 처음이고, 피그마가 서툰 팀원이 많았습니다.
와이어프레임 단계에서 협업을 위해 색을 맞추는 것이 중요하다고 판단하고 css를 토큰화 하여 관리하기로 약속 하였습니다.

#### **1. 디자인 일관성 유지**
디자인 토큰은 색상, 폰트 크기, 간격 등의 속성을 중앙 집중화하여 관리할 수 있게 해줍니다. 이를 통해 모든 팀원이 동일한 디자인 기준을 따르게 되어, 제품 전반에 걸쳐 일관된 사용자 경험(UX)을 제공합니다.

- **하루-담은 사용 예:**  
  ```css
    --base-white: #ffffff;
    --base-black: #000000;
    --base-content-dark-text: #222222;
    --base-content-sub-text: #999999;

    --primary-color: #284521; 
    --secondary-color: #8E9866;
    --accent-color: #FA8125;
    --warning-color: #FBBC05;
    --important-color: #EA4335;
    --light-gray-color:#E5E4E7;

    --pale-sage-color :#BCC89A;
    --soft-pistachio-color :#DDE9B0;

    --neutral-gray-color: #DDD; 
    --background-light-color: #F9F9F9
  ```

#### **2. 효율적인 협업과 커뮤니케이션**
이 색상을 토큰화 하여 관리한 덕분에, 와이어 프레임에서 브랜드 primary-color를 중간에 변경하는 상황에서도 코드 변경을 최소화 하고, 다른 팀원의 작업에도 방해가 되지 않도록 하여 쉽게 바꿀 수 있었습니다.

- **하루-담은 사용 예:**  
  피그마 "Primary Color"를 변경하면, 개발자는 CSS 변수만 업데이트하면 전체 시스템에 반영됨.

#### **3. 유지보수 용이성**
중앙화된 디자인 토큰 파일만 수정하면 전체 애플리케이션에 변화가 적용되므로, 대규모 프로젝트에서 유지보수가 훨씬 수월해집니다. 특히 브랜드 리뉴얼이나 테마 변경 시 강력한 이점을 제공합니다.

저희는 폰트를 토큰화 하여 관리하여, 프로젝트 중간 폰트 패밀리를 쉽게 수정 할 수 있었습니다.

- **하루-담은 사용 예:**  
  다크 모드와 라이트 모드를 디자인 토큰으로 쉽게 전환 가능.  
  ```css
  @font-face {
    font-family: 'Pretendard-Regular';
    src: url('https://fastly.jsdelivr.net/gh/Project-Noonnu/noonfonts_2107@1.1/Pretendard-Regular.woff') 
  format('woff');
    font-weight: 400;
    font-style: normal;
  }
  
  :root {
    font-family: Pretendard-Regular;
  }

  ```