# 빈 줄(Blank lines)
* 빈 줄은 명령문 그룹의 영역을 표시하기 위하여 사용한다.

<br/>

## `package` 선언 후 빈 줄 삽입
_좋은 예_
```java
package com.example.myapp;

import java.util.List;
```

<br/>

## `import` 선언의 순서와 빈 줄 삽입
* import 구절은 아래와 같은 순서로 그룹을 묶어서 선언한다.
1. static imports
2. `java.`
3. `javax.` or `jakarta.` (스프링 부트 3.0 부터 jakarta로 변경)
4. `org.`
5. `net.`
6. `com.*`
7. 1~6을 제외한 패키지에 있는 클래스

* 각 그룹 사이에는 빈줄을 삽입한다. 
* 같은 그룹 내에서는 알파벳 순으로 정렬한다.

_좋은 예_
```java
package com.example.myapp;

import java.util.List;
import java.util.ArrayList;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
```
> 이 규칙은 대부분 IDE에서 자동으로 정리해주는 대로 쓰기 때문에 IDE 설정을 일치시키는데 신경을 써야 한다.

<br/>

## 메소드 사이에 빈 줄 삽입
* 메서드의 선언이 끝난 후 다음 메서드 선언이 시작되기 전에 빈줄을 삽입한다. 

_좋은 예_
```java
public void setId(int id) {
    this.id = id;
}

public void setName(String name) {
    this.name = name;
}
```