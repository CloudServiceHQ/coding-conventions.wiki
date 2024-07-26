# 코드 컨벤션

<aside>
💡 React & Next 14 AppRouter 방식에 대한 컨텍스트 및 지침을 제공합니다.
상태 관리는 React-Query, Zuatand를 사용합니다.

</aside>

# 1. 코드 스타일 가이드

## 1. 명명

---

- 숫자와 한국어 발음의 표기 사용은 지양
- 반복문의 변수에 한해서 `i,j,a,b` 등 간단한 이름을 사용

- 다음과 같은 접두어를 사용하여 명명하도록 지향합니다.
    - `get` 값을 반환함
    - `set` 값을 대입함
    - `is` 무언가를 확인하고, Boolean값을 반환 함
    - `show` 무언가를 보여줌
    - `calc` 무언가를 계산함
    - `create` 무언가를 생성함
    - `remove` 무언가를 삭제함
    - `on` props에 실제 이벤트가 연결되어 있을 때 사용
    - `handler` 이벤트가 발생했을 때 호출되는 실제 함수에 사용
    
    ```jsx
    // Counter 컴포넌트(상위)
    const Counter = () => {
      const [count, setCount] = useState(0);
    
      // 실질적인 UI or 비즈니스 로직을 처리하는 이벤트 핸들러
      // 컴포넌트의 이벤트 관련된 파라미터들은 없고, 로직에 필요한 데이터만 받는다.
      const handleCountChange = (offset) => {
        setCount(count + offset)
      }
    
      return <ButtonPlus onCountChange={handleCountChange} />
    }
    
    // ButtonPlus 컴포넌트(하위)
    const ButtonPlus = ({ onCountChange }) => {
    
      // 특정 컴포넌트에 바인딩한 이벤트가 발생했을 때 수행되는 이벤트 핸들러
      // props 로 받을 UI or 비즈니스 로직을 담당하는 이벤트 핸들러들이 수행된다.
      const handlePlusButtonClick = (event) => {
           onCountChange(event.target.value);
      }
    
      return <button type="button" value={1} onClick={handlePlusButtonClick}>+</button>
    }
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
    function GameList({gameList} : IProps) {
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
    
    export default GameList;
    ```
    

- 설명하는 이름으로 정의
    
    ```tsx
    // bad
    function q() {
      // ...
    }
    
    // good
    function query() {
      // ...
    }
    ```
    

- 객체, 함수 및 인스턴스의 이름은 camelCase
    
    ```tsx
    // bad
    const OBJEcttsssss = {};
    const this_is_my_object = {};
    function c() {}
    
    // good
    const thisIsMyObject = {};
    function thisIsMyFunction() {}
    ```
    

- 생성자나 클래스, 컴포넌트의 이름은 PascalCase
    
    ```tsx
    // bad
    function user(options) {
      this.name = options.name;
    }
    
    const bad = new user({
      name: 'nope',
    });
    
    // good
    class User {
      constructor(options) {
        this.name = options.name;
      }
    }
    
    const good = new User({
      name: 'yup',
    });
    
    function Dummy() {
      return <div>Dummy</div>;
    }
    ```
    

- 맨 앞이나 맨 뒤는 밑줄 사용 금지
    
    ```tsx
    // bad
    this.__firstName__ = 'Panda';
    this.firstName_ = 'Panda';
    this._firstName = 'Panda';
    ```
    

- 기본 파일 이름은 기본 내보내기 이름과 정확히 일치
    
    ```tsx
    // file 1 contents
    class CheckBox {
      // ...
    }
    export default CheckBox;
    
    // file 2 contents
    export default function fortyTwo() { return 42; }
    
    // file 3 contents
    export default function insideDirectory() {}
    
    // in some other file
    // bad
    import CheckBox from './checkBox'; 
    import FortyTwo from './FortyTwo'; 
    import InsideDirectory from './InsideDirectory'; 
    
    // bad
    import CheckBox from './check_box'; 
    import forty_two from './forty_two'; 
    import inside_directory from './inside_directory'; 
    import index from './inside_directory/index'; 
    import insideDirectory from './insideDirectory/index'; 
    
    // good
    import CheckBox from './CheckBox'; 
    import fortyTwo from './fortyTwo'; 
    import insideDirectory from './insideDirectory'; 
    
    ```
    

- 함수를 export-default할 때는 camelCase를 사용하세요. 파일 이름은 함수 이름과 동일
    
    ```tsx
    function makeStyleGuide() {
      // ...
    }
    
    export default makeStyleGuide;
    ```
    
- 생성자/클래스/싱글톤/함수 라이브러리/베어 객체를 내보낼 때 PascalCase를 사용
    
    ```tsx
    const AirbnbStyleGuide = {
      es6: {
      },
    };
    
    export default AirbnbStyleGuide;
    ```
    
- 상수는 Snake case를 대문자로 사용
    
    ```tsx
    export const API_KEY = 'SOMEKEY';
    
    // good
    export const MAPPING = {
      key: 'value',
    };
    ```
    

- 약어와 두문자어는 항상 모두 대문자로 표시하거나 모두 소문자로 표시
    
    ```tsx
    // bad
    import SmsContainer from './containers/SmsContainer';
    
    // bad
    const HttpRequests = [
      // ...
    ];
    
    // best
    import TextMessageContainer from './containers/TextMessageContainer';
    
    // best
    const requests = [
      // ...
    ];
    ```
    

- 속성/메서드의 값이 `boolean`, 인 경우 `isVal()` 명명
    
    ```tsx
    // bad
    if (!dragon.age()) {
      return false;
    }
    
    // good
    if (!dragon.isAge()) {
      return false;
    }
    ```
    

- 컴포넌트 파일 만들 때, 아래와 같이 명명할 것
    - 다른 페이지와 `Table`이 중복 되어도 경로가 다르기 때문에 경로로 구분 할 것
    
    ```tsx
    components/
    └── Mypage/
        ├── Table/
        │   ├── Table.js
        │   ├── TableHeader.js
        │   └── TableBody.js
        └── Mypage.js
    ```
    

## 2. 선언

---

- `var` 선언을 지양 하고, `const` `let` 을 지향 합니다.
    
    ```tsx
    // bad
    var a = 1;
    var b = 2;
    
    // good
    const a = 1;
    const b = 2;
    
    // bad
    var count = 1;
    if (true) {
      count += 1;
    }
    
    // good, use the let.
    let count = 1;
    if (true) {
      count += 1;
    }
    ```
    

- 변수 할당을 체이닝 금지
    
    ```tsx
    // bad
    (function example() {
      let a = b = c = 1;
    }());
    
    console.log(a); // throws ReferenceError
    console.log(b); // 1
    console.log(c); // 1
    
    // good
    (function example() {
      let a = 1;
      let b = a;
      let c = a;
    }());
    
    console.log(a); // throws ReferenceError
    console.log(b); // throws ReferenceError
    console.log(c); // throws ReferenceError
    
    // the same applies for `const`
    ```
    

- 변수 선언은 const → let 끼리 순서대로 선언
    
    ```tsx
    // bad
    let i, len, dragonball,
        items = getItems(),
        goSportsTeam = true;
    
    // bad
    let i;
    const items = getItems();
    let dragonball;
    const goSportsTeam = true;
    let len;
    
    // good
    const goSportsTeam = true;
    const items = getItems();
    let dragonball;
    let i;
    let length;
    ```
    

- 합리적 위치에 변수 선언
    
    ```tsx
    // bad - unnecessary function call
    function checkName(hasName) {
      const name = getName();
    
      if (hasName === 'test') {
        return false;
      }
    
      if (name === 'test') {
        this.setName('');
        return false;
      }
    
      return name;
    }
    
    // good
    function checkName(hasName) {
      if (hasName === 'test') {
        return false;
      }
    
      const name = getName();
    
      if (name === 'test') {
        this.setName('');
        return false;
      }
    
      return name;
    }
    ```
    

- 단항 증가 및 감소( `++`, `--`) 사용을 피할 것
    
    ```tsx
    // bad
    const array = [1, 2, 3];
    let num = 1;
    num++;
    --num;
    
    let sum = 0;
    let truthyCount = 0;
    for (let i = 0; i < array.length; i++) {
      let value = array[i];
      sum += value;
      if (value) {
        truthyCount++;
      }
    }
    
    // good
    const array = [1, 2, 3];
    let num = 1;
    num += 1;
    num -= 1;
    
    const sum = array.reduce((a, b) => a + b, 0);
    const truthyCount = array.filter(Boolean).length;
    ```
    

## 3. 객체

---

- 객체 생성을 위해 리터럴 구문을 사용
    
    ```tsx
    // bad
    const item = new Object();
    
    // good
    const item = {};
    ```
    

- 객체 메서드 단축형을 사용
    
    ```tsx
    // bad
    const atom = {
      value: 1,
    
      addValue: function (value) {
        return atom.value + value;
      },
    };
    
    // good
    const atom = {
      value: 1,
    
      addValue(value) {
        return atom.value + value;
      },
    };
    ```
    

- 동적 속성 이름을 가진 객체를 생성할 때 계산된 속성 이름을 사용
    
    ```tsx
    function getKey(k) {
      return `a key named ${k}`;
    }
    
    // bad
    const obj = {
      id: 5,
      name: 'San Francisco',
    };
    obj[getKey('enabled')] = true;
    
    // good
    const obj = {
      id: 5,
      name: 'San Francisco',
      [getKey('enabled')]: true,
    };
    ```
    

- 속성 값 단축형을 사용
    
    ```tsx
    const lukeSkywalker = 'Luke Skywalker';
    
    // bad
    const obj = {
      lukeSkywalker: lukeSkywalker,
    };
    
    // good
    const obj = {
      lukeSkywalker,
    };
    ```
    

- 객체 선언의 시작부분에 단축 속성을 그룹화
    
    ```tsx
    const anakinSkywalker = 'Anakin Skywalker';
    const lukeSkywalker = 'Luke Skywalker';
    
    // bad
    const obj = {
      episodeOne: 1,
      twoJediWalkIntoACantina: 2,
      lukeSkywalker,
      episodeThree: 3,
      mayTheFourth: 4,
      anakinSkywalker,
    };
    
    // good
    const obj = {
      lukeSkywalker,
      anakinSkywalker,
      episodeOne: 1,
      twoJediWalkIntoACantina: 2,
      episodeThree: 3,
      mayTheFourth: 4,
    };
    ```
    

- 잘못된 식별자인 속성만 인용
    
    ```tsx
    // bad
    const bad = {
      'foo': 3,
      'bar': 4,
      'data-blah': 5,
    };
    
    // good
    const good = {
      foo: 3,
      bar: 4,
      'data-blah': 5,
    };
    ```
    

- Object에 속성값이 있는지 확인할 경우, hasOwn  사용
    
    ```tsx
    const example = {};
    Object.hasOwn(example, "prop"); 
    // false - 'prop'이 정의되지 않았습니다
    
    example.prop = "exists";
    Object.hasOwn(example, "prop"); 
    // true - 'prop' 이 정의되었습니다
    
    example.prop = null;
    Object.hasOwn(example, "prop"); 
    // true - 자체 속성이 null 값으로 존재합니다
    
    example.prop = undefined;
    Object.hasOwn(example, "prop"); 
    // true - 자체 속성이 undefined 값으로 존재합니다
    ```
    

- 얕은 복사 객체 보다 객체 `spread` 를 선호
- 객체 나머지 매개변수 구문을 사용하여 특정 속성이 생략된 새 객체를 가져옴
    
    ```tsx
    const original = { a: 1, b: 2 };
    const copy = { ...original, c: 3 }; 
    // copy => { a: 1, b: 2, c: 3 }
    
    const { a, ...noA } = copy; 
    // noA => { b: 2, c: 3 }
    ```
    

## 4. 배열

---

- 배열 생성을 위해 리터럴 구문을 사용
    
    ```tsx
    // bad
    const items = new Array();
    
    // good
    const items = [];
    ```
    

- 배열 속성 추가시 `push` 사용
    
    ```tsx
    const someStack = [];
    
    // bad
    someStack[someStack.length] = 'abracadabra';
    
    // good
    someStack.push('abracadabra');
    
    ```
    

- `spread` 를 사용하여 복사
    
    ```tsx
    // bad
    const len = items.length;
    const itemsCopy = [];
    let i;
    
    for (i = 0; i < len; i += 1) {
      itemsCopy[i] = items[i];
    }
    
    // good
    const itemsCopy = [...items];
    ```
    

- 반복 가능한 객체 → 배열 시, `spread` 사용
    
    ```tsx
    const foo = document.querySelectorAll('.foo');
    
    // best
    const nodes = [...foo];
    ```
    

- 배열과 유사한 객체를 배열로 변환하는 데 사용
    
    ```tsx
    const arrLike = { 0: 'foo', 1: 'bar', 2: 'baz', length: 3 };
    
    // bad
    const arr = Array.prototype.slice.call(arrLike);
    
    // good
    const arr = Array.from(arrLike);
    ```
    
- 배열 메서드 콜백에서 return 문을 사용
- 함수 본문이 부작용 없이 표현식을 반환하는 단일 문으로 구성된 경우 return을 생략
    
    ```tsx
    // good
    [1, 2, 3].map((x) => {
      const y = x + 1;
      return x * y;
    });
    
    // good
    [1, 2, 3].map((x) => x + 1);
    
    // good
    [[0, 1], [2, 3], [4, 5]].reduce((acc, item, index) => {
      const flatten = acc.concat(item);
      return flatten;
    });
    
    // bad
    inbox.filter((msg) => {
      const { subject, author } = msg;
      if (subject === 'Mockingbird') {
        return author === 'Harper Lee';
      } else {
        return false;
      }
    });
    
    // good
    inbox.filter((msg) => {
      const { subject, author } = msg;
      if (subject === 'Mockingbird') {
        return author === 'Harper Lee';
      }
    
      return false;
    });
    ```
    

## 5. 구조 분해

---

- 객체의 여러 속성에 접근하고 사용할 때 객체 분해를 사용
    
    ```tsx
    // bad
    function getFullName(user) {
      const firstName = user.firstName;
      const lastName = user.lastName;
    
      return `${firstName} ${lastName}`;
    }
    
    // best
    function getFullName({ firstName, lastName }) {
    	return `${firstName} ${lastName}`;
    }
    ```
    

- 배열 분해 사용
    
    ```tsx
    const arr = [1, 2, 3, 4];
    
    // bad
    const first = arr[0];
    const second = arr[1];
    
    // good
    const [first, second] = arr;
    ```
    

- 여러 값을 반환할 때는 객체 분해를 사용
    
    ```tsx
    // good
    function processInput(input) {
      // then a miracle occurs
      return { left, right, top, bottom };
    }
    
    // the caller selects only the data they need
    const { left, top } = processInput(input);
    ```
    

## 6. 문자열

---

- eval() 은 문자열에서 취약점이 많기 때문에 사용 금지
- 불필요하게 이스케이프( `\`) 사용 금지

## 7. 함수

---

- 기본적으로 화살표 함수를 지향 합니다.
- 함수 매개변수 값을 직접 변경하지 말 것
- 함수 선언 시, `Function` 생성자를 사용하지 말 것

- 함수 선언 대신 명명된 함수 표현식을 사용
    
    ```tsx
    // bad
    function foo() {
      // ...
    }
    
    // bad
    const foo = function () {
      // ...
    };
    
    // good
    // lexical name distinguished from the variable-referenced invocation(s)
    const short = function longUniqueMoreDescriptiveLexicalFoo() {
      // ...
    };
    ```
    

- 즉시 호출 함수 표현식을 괄호로 묶음
    
    ```tsx
    // immediately-invoked function expression (IIFE)
    (function () {
      console.log('Welcome to the Internet.');
    }());
    ```
    

- `arguments`를 매개변수로 지정하지 말 것
- rest 구문 (`…`) 을 활용할 것

```tsx
// bad
function concatenateAll() {
  const args = Array.prototype.slice.call(arguments);
  return args.join('');
}

// good
function concatenateAll(...args) {
  return args.join('');
}
```

- 가변 함수를 호출하려면 `spread` 를 사용
    
    ```tsx
    // bad
    const x = [1, 2, 3, 4, 5];
    console.log.apply(console, x);
    
    // good
    const x = [1, 2, 3, 4, 5];
    console.log(...x);
    
    // bad
    new (Function.prototype.bind.apply(Date, [null, 2016, 8, 5]));
    
    // good
    new Date(...[2016, 8, 5]);
    ```
    

## 8. 화살표 함수

---

- 단일 문장으로 구성된 경우 중괄호를 생략하고 암묵적 반환을 사용. 
그렇지 않은 경우 중괄호를 유지하고 문장을 사용합니다.
    
    ```tsx
    // bad
    [1, 2, 3].map((number) => {
      const nextNumber = number + 1;
      `A string containing the ${nextNumber}.`;
    });
    
    // good
    [1, 2, 3].map((number) => `A string containing the ${number + 1}.`);
    
    // good
    [1, 2, 3].map((number) => {
      const nextNumber = number + 1;
      return `A string containing the ${nextNumber}.`;
    });
    
    // good
    [1, 2, 3].map((number, index) => ({
      [index]: number,
    }));
    
    // No implicit return with side effects
    function foo(callback) {
      const val = callback();
      if (val === true) {
        // Do something if callback returns true
      }
    }
    
    let bool = false;
    
    // bad
    foo(() => bool = true);
    
    // good
    foo(() => {
      bool = true;
    });
    ```
    

## 9. Import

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
    

## 10. Propertis

---

- 속성에 접근할 때는 점 표기법
    
    ```tsx
    const luke = {
      jedi: true,
      age: 28,
    };
    
    // bad
    const isJedi = luke['jedi'];
    
    // good
    const isJedi = luke.jedi;
    ```
    

- `[]` 변수를 사용하여 속성에 액세스할 때는 대괄호 표기법을 사용
    
    ```tsx
    const luke = {
      jedi: true,
      age: 28,
    };
    
    function getProp(prop) {
      return luke[prop];
    }
    
    const isJedi = getProp('jedi');
    ```
    

## 11. 비교 연산자 및 동등성

---

- `boolean`에는 단축형을 사용하지만 문자열과 숫자에는 명시적으로 비교
    
    ```tsx
    // bad
    if (isValid === true) {
      // ...
    }
    
    // good
    if (isValid) {
      // ...
    }
    
    // bad
    if (name) {
      // ...
    }
    
    // good
    if (name !== '') {
      // ...
    }
    
    // bad
    if (collection.length) {
      // ...
    }
    
    // good
    if (collection.length > 0) {
      // ...
    }
    ```
    

- 불필요한 3항 구문을 피할것
    
    ```tsx
    // bad
    const foo = a ? a : b;
    const bar = c ? true : false;
    const baz = c ? false : true;
    const quux = a != null ? a : b;
    
    // good
    const foo = a || b;
    const bar = !!c;
    const baz = !c;
    const quux = a ?? b;
    ```
    

- 널 병합 연산자( `??`)는 왼쪽 피연산자가 `null`또는 `undefined`일 때 오른쪽 피연산자를 반환
- 그렇지 않으면 왼쪽 피연산자를 반환합니다.
    
    ```tsx
    // bad
    const value = 0 ?? 'default';
    // returns 0, not 'default'
    
    // bad
    const value = '' ?? 'default';
    // returns '', not 'default'
    
    // good
    const value = null ?? 'default';
    // returns 'default'
    
    // good
    const user = {
      name: 'John',
      age: null
    };
    const age = user.age ?? 18;
    // returns 18
    ```
    

## 12. 제어문

---

- `if` 블록이 항상 문장을 실행 하면 `return`후속 `else`블록은 불필요
    
    ```tsx
    // bad
    function foo() {
      if (x) {
        return x;
      } else {
        return y;
      }
    }
    
    // good
    function foo() {
      if (x) {
        return x;
      }
    
      return y;
    }
    ```
    

- 제어문 대신 선택 연산자를 사용하지 말것
    
    ```tsx
    // bad
    !isRunning && startRunning();
    
    // good
    if (!isRunning) {
      startRunning();
    }
    ```
    

## 13. 주석

---

- 여러 줄로 된 주석에 사용 `/** ... */`.
    
    ```jsx
    // bad
    // make() returns a new element
    // based on the passed in tag name
    //
    // @param {String} tag
    // @return {Element} element
    function make(tag) {
    
      // ...
    
      return element;
    }
    
    // good
    /**
     * make() returns a new element
     * based on the passed-in tag name
     */
    function make(tag) {
    
      // ...
    
      return element;
    }
    ```
    

- 한 줄 주석은 주석 제목 위의 줄바꿈
- 블록의 첫 번째 줄이 아닌 한 주석 앞에 빈 줄
    
    ```tsx
    // bad
    const active = true;  // is current tab
    
    // good
    // is current tab
    const active = true;
    
    // bad
    function getType() {
      console.log('fetching type...');
      // set the default type to 'no type'
      const type = this.type || 'no type';
    
      return type;
    }
    
    // good
    function getType() {
      console.log('fetching type...');
    
      // set the default type to 'no type'
      const type = this.type || 'no type';
    
      return type;
    }
    
    // also good
    function getType() {
      // set the default type to 'no type'
      const type = this.type || 'no type';
    
      return type;
    }
    ```
    

- 읽기 쉽게 하려면 모든 주석을 공백으로 시작
    
    ```tsx
    // bad
    //is current tab
    const active = true;
    
    // good
    // is current tab
    const active = true;
    
    // bad
    /**
     *make() returns a new element
     *based on the passed-in tag name
     */
    function make(tag) {
    
      // ...
    
      return element;
    }
    
    // good
    /**
     * make() returns a new element
     * based on the passed-in tag name
     */
    function make(tag) {
    
      // ...
    
      return element;
    }
    ```
    

## 14. 공백

---

- 블록 뒤와 다음 문장 앞에 빈 줄
    
    ```tsx
    // bad
    if (foo) {
      return bar;
    }
    return baz;
    
    // good
    if (foo) {
      return bar;
    }
    
    return baz;
    
    // bad
    const obj = {
      foo() {
      },
      bar() {
      },
    };
    return obj;
    
    // good
    const obj = {
      foo() {
      },
    
      bar() {
      },
    };
    
    return obj;
    
    // bad
    const arr = [
      function foo() {
      },
      function bar() {
      },
    ];
    return arr;
    
    // good
    const arr = [
      function foo() {
      },
    
      function bar() {
      },
    ];
    
    return arr;
    ```
    

- 블록을 빈 줄로 채우지 말 것
    
    ```tsx
    // bad
    function bar() {
    
      console.log(foo);
    
    }
    
    // bad
    if (baz) {
    
      console.log(quux);
    } else {
      console.log(foo);
    
    }
    
    // bad
    class Foo {
    
      constructor(bar) {
        this.bar = bar;
      }
    }
    
    // good
    function bar() {
      console.log(foo);
    }
    
    // good
    if (baz) {
      console.log(quux);
    } else {
      console.log(foo);
    }
    ```
    

- 줄 끝에 공백을 두지 말 것

## 15. 타입 변환

---

- 문자열 변환
    
    ```tsx
    // => this.reviewScore = 9;
    
    // bad
    // typeof totalScore is "object" not "string"
    const totalScore = new String(this.reviewScore); 
    
    // bad
    // invokes this.reviewScore.valueOf()
    const totalScore = this.reviewScore + ''; 
    
    // bad
    // isn’t guaranteed to return a string
    const totalScore = this.reviewScore.toString(); 
    
    // good
    const totalScore = String(this.reviewScore);
    ```
    

- 숫자 변환
    
    ```tsx
    const inputValue = '4';
    
    // bad
    const val = new Number(inputValue);
    
    // bad
    const val = +inputValue;
    
    // bad
    const val = inputValue >> 0;
    
    // bad
    const val = parseInt(inputValue);
    
    // good
    const val = Number(inputValue);
    
    // good
    const val = parseInt(inputValue, 10);
    ```
    

- Boolean
    
    ```tsx
    const age = 0;
    
    // bad
    const hasAge = new Boolean(age);
    
    // good
    const hasAge = Boolean(age);
    
    // best
    const hasAge = !!age;
    ```
    

## 16. Hook

---

- Custom hook의 명칭은 use**[Feature]** 와 같이 작성합니다.

## 17. Type

---

- Type파일 생성시, 이름 뒤에 `Type`을 붙여줍니다.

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
    

---

# 2. 프로젝트 구조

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
 ┃ ┣ 📜page.module.css         # home 페이지에 사용될 css
 ┃ ┗ 📜page.tsx                # home 화면
 ┣ 📂constants                 # 사용될 상수값
 ┣ 📂lib                       # 공통으로 사용될 함수 정의
 ┃ ┣ 📜customAxios.ts        
 ┃ ┗ 📜ReactQueryProvider.tsx
 ┣ 📂store                     # 전역 상태관리 store 함수정의
 ┃ ┗ 📜useDummyStore.ts
 ┣ 📂type                      # Props로 넘겨 받을 타입 제외한 Interfaces
 ┃ ┗ 📜DummyType.ts
 ┗ 📜middleware.ts             # middleware 관련 정의
```

공통으로 사용이 필요한 Interface, Type 구문은 @types/… 폴더 아래에 작성합니다.

특정 컴포넌트에서 사용되는 Props의 인터페이스는 해당 컴포넌트의 import 하단에 작성합니다.

확장자는 .ts를 사용합니다.

I~, I~Props 방식으로 작성합니다.

```jsx
export type ICustom = ...
```

```jsx
import React from 'react';

interface OtherComponentProps {
	value1: string;
	value2: number;
	value3: boolean;
}

function OtherComponent({value1, value2, value3}: IProps) {
	...
	return <div>example</div>
}
```

# 3. 주요 라이브러리

## 1. Styles

---

- classnames 라이브러리를 사용하여 module.css 방식으로 관리
- css파일의 경우, `[component].module.css` 로 명명
    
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
    

## 2. Zustand

- 파일명은 use**[Feature]**Store 형태로 작성
- 내부 작성법 추가 예정

## 3. React-query

- https://github.com/ssi02014/react-query-tutorial
- 내부 작성법 추가 예정