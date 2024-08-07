# React Style Guide

태그: 코드 베이스

<aside>
💡 React & Next 14 AppRouter 방식에 대한 컨텍스트 및 지침을 제공합니다.
상태 관리는 React-Query, Zuatand를 사용합니다.

</aside>

# 1. Code

---

## 1. Component 명명

---

- 컴포넌트 파일 명은 `PascalCase`를 사용
- 컴포넌트 명과 파일명은 일치
- 컴포넌트 파일 만들 때, 아래와 같이 명명할 것
    - 다른 페이지와 `Table`이 중복 되어도 경로가 다르기 때문에 경로로 구분 할 것
    
    ```tsx
    components/
    └── Mypage/
        ├── Table/
        │   ├── Table.tsx
        │   ├── TableHeader.tsx
        │   └── TableBody.tsx
        └── Mypage.tsx
    ```
    
- 동일한 요소를 여러 번 사용하는 List & Item 형식의 컴포넌트는 다음과 같이 명칭을 작성합니다.
    - 상위요소 : **[Feature]**List
    - 하위요소 : **[Feature]**Item
    
    Swiper가 사용된 경우, 다음과 같이 명칭을 작성합니다.
    
    - 상위요소 : **[Feature]**Swiper
    - 하위요소 : **[Feature]**Card
    
    ```jsx
    import React from 'react';
    
    interface GameListProps {
    	gameList: Object[];
    }
    
    /**
     * 더미 컴포넌트
     */
    export default function GameList({gameList} : IProps) {
    	const [list, setList] = useState<Object[]>(gameList);
      
    	return 
    		...
    		{gameList.map((item, idx) => (
    				<GameItem 
    					key={item.XXX} 
    					image={item.XXX} 
    					subject={item.XXX} 
    					description={item.XXX} 
    					...
    				/>
    			)
    		)};
    	}
    ```
    

## 2. Import

---

- eslint-plugin-simple-import-sort을 사용하여 정렬합니다.
    
    ```jsx
    module.exports = {
        //...
        "plugins": ["simple-import-sort"],
        "rules": {
    				"simple-import-sort/imports": [
    		      "error",
    		      {
    		        "groups": [
    		          // Packages `react` related packages come first.
    		          [
    		            "^react",
    		            "^next",
    		            "^classnames",
    		            "^\\w",
    		            "^@"
    		          ],
    		          // Internal packages.
    		          [
    		            "^(@|components)(/.*|$)"
    		          ],
    		          // Side effect imports.
    		          [
    		            "^\\u0000"
    		          ],
    		          // Parent imports. Put `..` last.
    		          [
    		            "^\\.\\.(?!/?$)",
    		            "^\\.\\./?$"
    		          ],
    		          // Other relative imports. Put same-folder imports and `.` last.
    		          [
    		            "^\\./(?=.*/)(?!/?$)",
    		            "^\\.(?!/?$)",
    		            "^\\./?$"
    		          ],
    		          // Style imports.
    		          [
    		            "^.+\\.?(css)$"
    		          ]
    		        ]
    		      }
    		    ],
            "simple-import-sort/exports": "error"
    				...
        }
    }
    ```
    

- 해당 프로젝트에서는 alias로 지정된 경로를 사용합니다. 
지정된 상대 경로는 다음과 같습니다.

```jsx
...
	"paths": {
      "@api/*": ["api/*"],
      "@components/*": ["components/*"],
      "@hooks/*": ["hooks/*"],
      "@layouts/*": ["layouts/*"],
      "@lib/*": ["lib/*"],
      "@pages/*": ["pages/*"],
      "@styles/*": ["styles/*"],
      "@interface/*": ["types/*"]
    }
...
```

- Eslint의 import/sort 규칙에서 제공하는 순으로 import 구문을 작성합니다.
    
    ```jsx
    import React from 'react';
    import { useAPI } from '@api/[api]';
    import Component from '@components/[component]';
    import useCustomHook from '@hooks/[customHook]'
    import { IType } from '@interface/[type]';
    
    import styles from '@components/[.css]';
    ...
    ```
    

## 3. Hook

---

- Custom hook의 명칭은 use**[Feature]** 와 같이 작성합니다.

## 4. Type

---

- 확장자는 .ts를 사용합니다.
- Type파일 생성시, 이름 뒤에 `Type`을 붙여줍니다.
- 최대한 중복되는 타입은 줄이고, `extends` 를 활용하여 타입을 선언해 줍니다.
- 특정 컴포넌트에서 사용되는 Props의 인터페이스는 해당 컴포넌트의 import 하단에 작성합니다.

- **타입 선언은 interface를 사용하고,** 앞에 이름 뒤에 `Type`를 붙여줌
    
    ```tsx
    interface UserInfoType {
    	email : string;
    	name : string;
    }
    ```
    

- Component에 받는 Props 타입은 [Component]Props로 명명
    
    ```tsx
    interface GameListProps {
    	gameList: Object[];
    }
    
    function GameList({gameList} : GameListProps ) {
    	...
    }
    ```
    

## 5. Styles

---

- css파일의 경우, `[component].module.css` 로 명명
- classnames 라이브러리를 사용하여 module.css 방식으로 관리

```html
// 조건이 필요 없을 경우
<div className={style.actionButtons}>
	// 조건이 필요 한 경우
  <div
    className={cx(
      style.commentButton,
      white && style.white,
    )}
  />
</div>
```

- Inline CSS 는 지양하고, 조건이 필요할 경우, 클래스 명을 활용하여 css파일로 관리
    
    ```tsx
    // bad
    <i className={'icon-share md'} style={{color: `${isDisabled ? '#fff' : ''}`}}/>
    
    // good
    <i className={`icon-share md ${isDisabled && 'gray'}`} />
    ```
    

# 2. 프로젝트 구조

---

- App-Router 방식을 사용합니다.
- 2번 이상 사용되는 Component나 Style 파일의 경우 폴더 구조를 변경하여 공통으로 묶을 수 있도록 상황에 따라 정의한다.

```jsx
📦public
 ┣ 📂fonts                     # 사용하는 font폴더
 ┗ 📂images                    # 이미지 폴더
📦src
 ┣ 📂app
 ┃ ┣ 📂_api                    # B/E API Server 연결
 ┃ ┃ ┗ 📜useDummyAPI.ts 
 ┃ ┣ 📂_component              # 공통 사용될 Component
 ┃ ┣ 📂_hook                   # 공통 사용될 hook
 ┃ ┣ 📂[name]                  # route 될 페이지
 ┃ ┃ ┣📂_component              # [name] 사용될 Component
 ┃ ┣ ┗📂_hook                   # [name] 사용될 hook
 ┃ ┣ 📜globals.css             # 공통 css
 ┃ ┣ 📜layout.tsx              # 공통 layout 
 ┃ ┗ 📜page.tsx                # home 화면
 ┣ 📂constants                 # 사용될 상수값
 ┣ 📂lib                       # 공통으로 사용될 함수 정의
 ┃ ┣ 📜customAxios.ts        
 ┃ ┗ 📜ReactQueryProvider.tsx
 ┣ 📂store                     # 전역 상태관리 store 함수정의
 ┃ ┗ 📜useDummyStore.ts
 ┣ 📂type                      # Props로 넘겨 받을 타입 제외한 Interfaces
 ┃ ┣ 📂[name]                  # 특정 component에서 사용될 타입 폴더
 ┃ ┗ 📜DummyType.ts
 ┗ 📜middleware.ts             # middleware 관련 정의
```