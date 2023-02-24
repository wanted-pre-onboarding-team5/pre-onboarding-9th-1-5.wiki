## 1. Best Practice를 만들어나갈 레포 정하기

---

- 김지운:
저는 제 코드를 머지하는게 좋지 않을까 생각합니다. 잘 작성된 코드여서가 아니라, 컴포넌트가 쪼개져있지 않고, 디렉토리 구조에 주관이 없어 리팩토링하기 쉬운 코드라는 생각이 들었습니다. 제 코드를 머지 하고 나서, 컴포넌트를 어떻게 쪼갤지 협의할 수 있고, 디렉토리 구조를 협의 볼 수 있지 않을까 생각했습니다. 또, 다른 분들의 코드가 가진 장점을 합치기에 pure한 코드라고 생각했습니다….
- 석창환: 저도 지운님이나 승훈님 레포가 아주 간단한 구조로 되어있어서 채워넣을 께 많은 것 같아 저희가 의견을 합치기 적합하다고 생각합니다. 그러면 시간이 너무 걸릴까요?
- 강승훈: 저는 현오님이나 자윤님 코드가 좋다고 생각합니다. 두 분 코드가 잘 나뉘어져 있어서 배울 점이 많고 best practice에 가는 데 가장 좋다고 생각합니다. 다만, 이 코드를 설명받고 이해하는데 시간이 더 걸릴까 그게 더 걱정되긴하네요. 추가로 CRUD todo 부분을 구현할 때에도 이 코드로 진행하면 이틀내에 할 수 있을까 생각이 듭니다.
- 박한나:
저는 현오님 코드를 머지하는 것이 좋다고 생각합니다. 폴더의 구조 및 컴포넌트 재활용성이 우수하다고 생각해서 이를 토대로 작성하면 best practice에 보다 가까워지지 않을까 생각합니다.
- 박준수:
    
    현오님 코드가 좋은 것 같습니다. utils가 인상적이었고 강의 커리큘럼에 utils관련 내용이 있어 선행이 될 것 같습니다. 폴더 구조도 좋은 것 같습니다.
    
- 이자윤
    - 폴더 구조 및 컴포넌트 분할 기준을 가장 중점적으로 봤을 때, 저의 코드를 추천하고 싶습니다.
        - 물론 모든 부분이 다 Best Practice라고 생각하지는 않습니다. 하지만 첫 번째 PR에서 머지할 때는 우선 폴더 구조가 가장 중요하다고 생각했습니다.
            - 첫 번째 PR에서 머지를 하게 되면, 큰 구조를 따라 추후 코드를 덧붙여 나가는 식으로 진행이 될 것입니다.
        - 저의 폴더 구조는 각 폴더가 하는 일이 명확하게 잘 분리가 되어있다고 생각합니다. 폴더 이름이 직관적이기 때문에 무언가를 찾을 때도 쉽게 찾을 수 있습니다.
            - 폴더구조 참고
                
                ```jsx
                📦src
                 ┣ 📂apis
                 ┃ ┣ 📜loginApi.js
                 ┃ ┗ 📜todoApi.js
                 ┣ 📂components
                 ┃ ┗ 📜TodoListItem.jsx
                 ┣ 📂constants
                 ┃ ┗ 📜index.js
                 ┣ 📂context
                 ┃ ┗ 📜TodoProvider.jsx
                 ┣ 📂hooks
                 ┃ ┣ 📜useCheckAccount.jsx
                 ┃ ┣ 📜useInput.jsx
                 ┃ ┗ 📜useMovePage.jsx
                 ┣ 📂pages
                 ┃ ┣ 📂Error
                 ┃ ┃ ┗ 📜index.js
                 ┃ ┣ 📂SignIn
                 ┃ ┃ ┣ 📜index.js
                 ┃ ┃ ┗ 📜loader.js
                 ┃ ┣ 📂SignUp
                 ┃ ┃ ┗ 📜index.js
                 ┃ ┣ 📂Todo
                 ┃ ┃ ┣ 📜index.js
                 ┃ ┃ ┗ 📜loader.js
                 ┃ ┗ 📜index.js
                 ┣ 📜App.js
                 ┣ 📜index.js
                 ┗ 📜router.js
                ```
                
        - 특별한 디자인 패턴이 적용되지 않았다는 점도 8명의 협업에서는 장점이라고 생각합니다. 좀더 쉽게 컴포넌트 분리를 분리해서 폴더 안에 넣는 것이 가능합니다.
- 김은우: 저는 현오님의 코드를 머지하는 것이 어떨까 생각했습니다. 어느정도의 구조화는 필요한 것 같다는 생각이 있는데 너무 복잡하지 않고 가장 보편적으로 사용하는 구조라고 생각이 돼서 리팩토링의 시간을 절약할 수 있다고 생각합니다!
- 조현오: 전체적으로 `useCallback` 을 잘 활용하신 부분이 좋아보였는데, 창환님 코드에서 `privateRoute` 처리 한 부분이 좋았고, 자윤님 코드에서 `createBrowserRouter` 를 활용한 코드도 좋아 보였습니다!  그리고 은우님 코드에서 컴포넌트화가 잘 되어 있던 코드도 좋았습니다. 저는 은우님 코드 base로 해서 장점들을 가져오는게 좋아 보이는 것 같습니다.

## 2. 로그인 / 회원가입 코드 리뷰 (이슈#3)
<html>
<body>
<!--StartFragment-->

  | 깃 아이디 | 좋았던 점
-- | -- | --
승훈 | seunghoonKang | - 준수: disabled를 따로 state로 만들어 disabled 처리를 하신게 인상적이었습니다!


<ul>
<li>은우: 폼 인풋들을 하나의 상태로 관리한 부분이 좋았습니다! |
| 은우 | eunoo1995 | - 현오: 컴포넌트화가 잘 되어있었다고 생각합니다!</li>
<li>승훈: authForm 같은 부분이 잘 나뉘어 좋았습니다</li>
<li>준수: 하위 컴포넌트를 한번에 내보낼 때 import경로 간소화가 좋았습니다.</li>
<li>창환: containers폴더를 따로 만들어서 관리하시는 게 눈에 띄었습니다 |
| 준수 | junsu1220 | - 승훈: usecallback이나 lazy 같은 최적화를 시도하는 부분이 좋았습니다!</li>
<li>창환: 로그인 처리에서 사용자에게 알맞은 경고문구를 보여주기 위해서 에러메세지 처리하는 것 좋았습니다.</li>
<li>은우: Suspense를 사용하여 로딩 처리를 통해 사용자 경험을 고려한 부분이 좋았습니다! |
| 한나 | hannaax | - 승훈: 컴포넌트를 크게 나누지 않아, 오히려 그 부분이 좋았습니다.</li>
<li>준수: 조건부로 유저가 잘못입력했을때 에러메세지가 나오게 한 점이 좋았습니다.</li>
<li>은우: axios 인스턴스를 사용할 때 토큰을 처리하는 부분의 interceptors 활용이 좋았습니다! |
| 창환 | Seok-CH | - 현오: privateRoute 처리 한 부분이 좋았습니다.</li>
<li>자윤: <a href="https://github.com/wanted-pre-onboarding-team5/wanted-pre-onboarding-frontend-week1/pull/9/files/09fb48e7a411b3cf16f478eeaf0b046357ab3968#diff-b8c27f460741f016f40467bfb4c301c0a220b9a4155bfa2050fe3a2106e88038%EB%A5%BC">https://github.com/wanted-pre-onboarding-team5/wanted-pre-onboarding-frontend-week1/pull/9/files/09fb48e7a411b3cf16f478eeaf0b046357ab3968#diff-b8c27f460741f016f40467bfb4c301c0a220b9a4155bfa2050fe3a2106e88038를</a> 따로 뺀 것이 깔끔하다고 생각했습니다.</li>
<li>승훈: router 처리 부분이 제가 아는 것과 달라 새로웠습니다.</li>
<li>준수: pr첫화면에서의 폴더구조와 auth-server, todo-server나눈게 좋았습니다.</li>
<li>은우: react-router 로직을 분리한 부분이 인상깊었습니다! |
| 자윤 | Jaypedia | - 현오: createBrowserRouter 를 활용하신 점이 좋았습니다.</li>
<li>승훈: 컴포넌트의 재사용성, hook을 활용하는 것들이 인상깊었습니다.</li>
<li>준수: pr의 상세한 설명과 useInput에서의 onReset에서 배웠습니다.</li>
<li>창환: react-router에서 loader을 활용하여 렌더링 되기전에 로직을 처리하는 코드가 좋았습니다.</li>
<li>은우: 커스텀 훅의 활용과 loader를 활용한 부분이 인상깊었습니다! |
| 현오 | letsjo | - 자윤: 재사용 가능한 공통 컴포넌트를 Button, Toggle, Input 등으로 만든 것이 좋았습니다.</li>
<li>승훈: 재사용성 높은 컴포넌트들이 많아 인상깊었습니다.</li>
<li>준수: 컴포넌트들이 아주 작게 쪼개진 것이 인상적이었습니다.</li>
<li>창환: 성능을 위해서 코드 스플리팅을 적용한 것이 좋았습니다.</li>
<li>은우: 재사용을 위한 컴포넌트 분리와 객체 동결이 인상깊었습니다! |</li>
</ul>
<!--EndFragment-->
</body>
</html>|  | 깃 아이디 | 좋았던 점 |
| --- | --- | --- |
| 승훈 | seunghoonKang | - 준수: disabled를 따로 state로 만들어 disabled 처리를 하신게 인상적이었습니다!
- 은우: 폼 인풋들을 하나의 상태로 관리한 부분이 좋았습니다! |
| 은우 | eunoo1995 | - 현오: 컴포넌트화가 잘 되어있었다고 생각합니다!
- 승훈: authForm 같은 부분이 잘 나뉘어 좋았습니다
- 준수: 하위 컴포넌트를 한번에 내보낼 때 import경로 간소화가 좋았습니다.
- 창환: containers폴더를 따로 만들어서 관리하시는 게 눈에 띄었습니다 |
| 준수 | junsu1220 | - 승훈: usecallback이나 lazy 같은 최적화를 시도하는 부분이 좋았습니다!
- 창환: 로그인 처리에서 사용자에게 알맞은 경고문구를 보여주기 위해서 에러메세지 처리하는 것 좋았습니다.
- 은우: Suspense를 사용하여 로딩 처리를 통해 사용자 경험을 고려한 부분이 좋았습니다! |
| 한나 | hannaax | - 승훈: 컴포넌트를 크게 나누지 않아, 오히려 그 부분이 좋았습니다.
- 준수: 조건부로 유저가 잘못입력했을때 에러메세지가 나오게 한 점이 좋았습니다.
- 은우: axios 인스턴스를 사용할 때 토큰을 처리하는 부분의 interceptors 활용이 좋았습니다! |
| 창환 | Seok-CH | - 현오: privateRoute 처리 한 부분이 좋았습니다.
- 자윤: [https://github.com/wanted-pre-onboarding-team5/wanted-pre-onboarding-frontend-week1/pull/9/files/09fb48e7a411b3cf16f478eeaf0b046357ab3968#diff-b8c27f460741f016f40467bfb4c301c0a220b9a4155bfa2050fe3a2106e88038를](https://github.com/wanted-pre-onboarding-team5/wanted-pre-onboarding-frontend-week1/pull/9/files/09fb48e7a411b3cf16f478eeaf0b046357ab3968#diff-b8c27f460741f016f40467bfb4c301c0a220b9a4155bfa2050fe3a2106e88038%EB%A5%BC) 따로 뺀 것이 깔끔하다고 생각했습니다.
- 승훈: router 처리 부분이 제가 아는 것과 달라 새로웠습니다.
- 준수: pr첫화면에서의 폴더구조와 auth-server, todo-server나눈게 좋았습니다.
- 은우: react-router 로직을 분리한 부분이 인상깊었습니다! |
| 자윤 | Jaypedia | - 현오: createBrowserRouter 를 활용하신 점이 좋았습니다.
- 승훈: 컴포넌트의 재사용성, hook을 활용하는 것들이 인상깊었습니다.
- 준수: pr의 상세한 설명과 useInput에서의 onReset에서 배웠습니다.
- 창환: react-router에서 loader을 활용하여 렌더링 되기전에 로직을 처리하는 코드가 좋았습니다.
- 은우: 커스텀 훅의 활용과 loader를 활용한 부분이 인상깊었습니다! |
| 현오 | letsjo | - 자윤: 재사용 가능한 공통 컴포넌트를 Button, Toggle, Input 등으로 만든 것이 좋았습니다.
- 승훈: 재사용성 높은 컴포넌트들이 많아 인상깊었습니다.
- 준수: 컴포넌트들이 아주 작게 쪼개진 것이 인상적이었습니다.
- 창환: 성능을 위해서 코드 스플리팅을 적용한 것이 좋았습니다.
- 은우: 재사용을 위한 컴포넌트 분리와 객체 동결이 인상깊었습니다! |