```
char* ptr = "hello"; // 수정할 수 없음. 리터럴은 const 이지만 하위호환성 때문에 혀용함.
const char* ptr = "hello"; // const 로 사용하는 것이 좋다. 리터럴 풀링됨.

char arr[] = "hello"; // 배열의 초기값으로 리터럴 사용. 리터럴 풀링 안됨. NULL 포함.
```