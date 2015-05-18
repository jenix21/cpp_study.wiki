#### Upcasting
객체의 값이 복사되는 방식으로 캐스팅이 되면, 서버 클래스가 날아가 버림(slicing)

포인터나 참조형으로 캐스팅.

#### Covariant return type (공변 리턴 타입)
서브 클래스에서 메소드를 오버라이드 할 때, 리턴 타입이 하위 타입(sub type)을 리턴할 수 있다.

#### 파라미터 변경
파라미터가 다르면 오버라이드 하지 않는다.

but, 메소드 명이 동일할 경우, 부모 클래스의 메소드가 가려진다. (서브 클래스에서 호출할 수 없음, C++ 표준에서 원래 메소드가 가려지도록 하고있음)
```
class sub : public Super {
public:
  Sub();
  using Super::someMethod; // 명시적으로 상속 받도록 함.
```

#### override
예들 들어, 부모 클래서에서 서브 클래스가 오버라이드한 메소드의 파라미터를 변경할 경우,
서브 클래스에서 오버라이드한 메소드는 추가한 것 처럼 동작 함.
이런 경우 오류를 내기 위해, 선언에 override 추가.
```
virtual void someMethod(int i) override;
```

#### 생성자 상속 (C++11)
```
class Super {
public:
  Super(const std::string& str);
  Super(float f);
};
class Sub : public Super {
public:
  using Super::Super; // 생성자 상속
  Sub(float f); // 생성자 오버라이딩
}
```
제약사항 - 부모 생성자를 모두 상속 받게됨(선택할 수 없음), 다중상속의 경우 부모 클래스들 사이에 파라미터 목록이 동일한 경우가 있으면 상속받을 수 없음(어느 부모의 생성자를 호출할지 알 수 없음)
```
class Sub : public Super1, public Super2 {
public:
  using Super1::Super1;
  using Super2::Super2;
  Sub(char c);
  Sub(flaot); // 동일한 파라미터 목록으로 정의해서 모호함을 피함.
};
...
Sub::Sub(float f) : Super1(f), Super2(f) {} // 부모 클래스 초기화
```
부모 클래스 생성자를 사용할 경우, 서브 클래스 멤버가 초기화 되지 않을 수 있음.
```
class Sub : public Super {
public:
  using Super::Super;
  Sub(int i) : Super(""), mInt(i) {}
protected:
  int mInt = 0; // in-class member initialization (c++11) 을 통해 해결!
};
```

#### 메소드 오버라이딩 특수한 경우
##### 동일한 static 메소드가 있는 경우
```
SuperStatic::beStatic(); // 스코프 연산자로 호출
SubStatic::beStatic();
// 객체로 호출
SubStatic sub;
SuperStatic& sup = sub;
sub.beStatic(); // SubStatic::beStatic()
sup.beStatic(); // SuperStatic::beStatic()
// 컴파일 시점에 타입 정보만 필요, 객체는 상관없음
```
##### 슈퍼 클래스의 오버로딩된 메소드
슈퍼 클래스에 같은 이름의 오버로딩된 메소드들이 있을 때,

서브 클래스에서 하나만 오버라이딩 하면, 나머지가 가려짐.

해당 클래스 계층에서만 가려짐, 다시 슈퍼 클래스로 포인터나 참조로 캐스팅하면 호출 가능.
```
class Super {
public:
  virtual void overload();
  virtual void overload(int i);
};
class Sub : public Super {
  using Super::overload; // 서브 클래스 계층에서 사용하도록 함. 단점은 모두 가져옴.
  virtual void overload();
};
```
