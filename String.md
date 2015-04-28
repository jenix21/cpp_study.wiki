```
char* ptr = "hello"; // 수정할 수 없음. 리터럴은 const 이지만 하위호환성 때문에 혀용함.
const char* ptr = "hello"; // const 로 사용하는 것이 좋다. 리터럴 풀링됨.

char arr[] = "hello"; // 배열의 초기값으로 리터럴 사용. 리터럴 풀링 안됨. NULL 포함.
```

#### string 클래스
basic_string 탬플릿 클래스의 char 타입 인스턴스.
c_str() 을 호출해서 const char* 를 얻을 수 있지만, 소멸되면 참조할 수 없음.
```
// c++11
string to_string(int val); // long, float, double 등 숫자->문자열 변환
wstring to_wsting(int val); // 와이드 문자열 버전
// stol, stof, stod 등. idx 는 변환 실패한 문자열 인덱스, base 는 2, 10진수 등 표현
int stoi(const string& str, size_t *idx=0, int base=10);
```

#### raw string literal
escape sequence (\t, \n 등)을 해석하지 않고, 일반 문자열로 취급.
```
// R"구분자옵션(문자열)구분자옵션"
//  - 문자열에 ) 가 포함되면 에러가 발생할 수 있으므로, 가능하면 구분자를 넣는 것이 좋음.
string str = R"-(test
123 \t)-";
```
데이터 베이스 쿼리 문자열이나, 정규 표현식 사용에 좋음.

#### 로컬라이제이션

