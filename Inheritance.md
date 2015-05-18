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

##### override
예들 들어, 부모 클래서에서 서브 클래스가 오버라이드한 메소드의 파라미터를 변경할 경우,
서브 클래스에서 오버라이드한 메소드는 추가한 것 처럼 동작 함.
이런 경우 오류를 내기 위해, 선언에 override 추가.
```
virtual void someMethod(int i) override;
```

