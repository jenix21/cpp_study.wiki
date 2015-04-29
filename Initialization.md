#### 유니폼 초기화
```
// C++11 이전
CircleSturct myCircle1 = {10, 10, 2.5}; // 구조체
CircleClass myCircle2(10, 10, 2.5);

// C++11
CircleSturct myCircle1 = {10, 10, 2.5}; // myCircle1{10, 10, 2.5};
CircleClass myCircle2 = {10, 10, 2.5}; // myCircle2{10, 10, 2.5}
```
* 장점
 * 동일한 초기화 방식
 * 축소변환 (narrowing) 방지
```
// 대입, 함수 호출의 경우
int i = 3.14; // 3으로 변환됨.
int j = {1.22}; // 컴파일 오류
```
stl 컨테이너
```
std::vector<string> vec;
vec.push_back("Str1");
vec.push_back("Str2");

std::vector<string> vecs = {"Str1", "Str2"};
```
동적 할당 배열
```
int* arr = new int[3]{0, 1, 2};
```
생성자 초기화 목록
```
class MyC
public:
  MyC(): mArray{0, 1, 2} {}
private:
  int mArray[4];
```