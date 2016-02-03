## 항목 23: std::move 와 std::forward 를 숙지하라.

## 항목 24: 보편 참조와 오른값 참조를 구분하라.

&& 는 `오른값 참조` 일 수도 있고, `보편 참조` 일 수도 있다.

오른값 참조는 형식 연역이 일어나는 경우를 특정지어 의미하며,
보편 참조는 형식 연역이 일어나는 경우, 왼값에도 묶일 수 있고 심지어 const, volatile 에도 묶일 수 있음을 의미 한다.
```
// 오른값 참조
void f(Widget&& param); 
Widget&& var1 = Widget();
template<typename T>
void f(std::vector<T>&& param);
// 보편 참조
auto&& var2 = var1;
template<typename T>
void f(T&& param);
```
보편 참조는 참조이므로 초기화 되어야 하며, 초기치에 따라 오른값인지 왼값인지 결정됨.
```
tempate<typename T>
void f(T&& param);

Widget w;
f(w);  // 왼값 전달, param 은 왼값 참조 Widget&
f(std::move(w)); // 오른값 전달, param 은 오른값 참조 Widget&&
```

보편참조는 형식연역이 관여되어야 하는데, 모든 형식연역이 아니라 특정 조건의 형식 연역 이어야 한다.

-> 딱 `T&&` 일 때만 된다.

