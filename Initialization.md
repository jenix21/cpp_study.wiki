#### 유니폼 초기화
```
// C++11 이전
CircleSturct myCircle1 = {10, 10, 2.5}; // 구조체
CircleClass myCircle2(10, 10, 2.5);

// C++11
CircleSturct myCircle1 = {10, 10, 2.5}; // myCircle1{10, 10, 2.5};
CircleClass myCircle2 = {10, 10, 2.5}; // myCircle2{10, 10, 2.5}
```
동일한 초기화 방식