### 파일 IO
```cpp
HANDLE CreateFile(
  LPCSTR filename,
  DWORD access_mode, // GENERIC_READ | GENERIC_WRITE
  DWORD share_mode, // 파일 공유 방식, 0 공유 불가, FILE_SHARE_READ 동시 읽기 가능, FILE_SHARE_WRITE 동시 쓰기 가능(같은 영역은 안됨)
  LPSECURITY_ATTRIBUTES security_attributes, // 보안속성 지정, 핸들을 자식에게 상속여부 용도로 쓸수있음, 디폴트는 NULL
  DWORD creation_disposition, // 파일 생성 방법, CREATE_ALWAYS, CREATE_NEW, OPEN_ALWAYS, OPEN_EXISTING, TRUNCATE_EXISTING
  DWORD flags_attributes, // 파일 특성 설정, 기본적으로 FILE_ATTRIBUTE_NORMAL 보통 파일이라는 의미.
  HANDLE template_file // 기존 파일의 특성 사용, 일반적으로 NULL (98/95 미지원하기 때문)
);
```

파일을 닫을 땐 다른 커널 오브젝트 핸들과 동일하게 `CloseHandle()` 호출.

## Windows Memory
* windows 에서는 메모리를 어떻게 다르게 사용하는가
* 리눅스에서 메모리 관련 데이터를 얻는 방법
  * xperf 데이터 -> framegraph

### 가상 메모리

윈도우는 3가지 종류의 메모리 타입 제공 - 가상 메모리, 힙, 공유 메모리

* 페이지의 상태 - RESERVE, COMMIT, FREE

RESERVE 는 메모리 사용 효율성을 높이기 위함. 실제로 물리 메모리 할당은 없지만, 연속된 공간 확보 가능.
RESERVE 상태로 만들고 필할때 COMMIT 상태로 변경함.

* 메모리 할당의 기본 단위는 페이지 크기 4K

Allocation Granularity Boundary

* 참고
  * [julia - repl.c](https://github.com/JuliaLang/julia/blob/master/ui/repl.c)
  * [llvm - memory.h](http://llvm.org/docs/doxygen/html/Memory_8h_source.html)
  * [The Guru's Guide to SQL Server Architecture and Internals](https://books.google.co.kr/books?id=HvD2-aqsDtAC&pg=PA150&lpg=PA150&dq=Allocation+Granularity+Boundary&source=bl&ots=POnH3EjqNe&sig=DrGumvR_egJZP3sBsUL4rneBwEw&hl=ko&sa=X&ved=0CDQQ6AEwAmoVChMIj7jozvWKyAIVQjKICh2V_wim#v=onepage&q=Allocation%20Granularity%20Boundary&f=false)
  * [Windows via C/C++](https://books.google.co.kr/books?id=r5tCAwAAQBAJ&pg=PT748&lpg=PT748&dq=Allocation+Granularity+Boundary&source=bl&ots=PR1AcgxoK0&sig=fjnLAQiO56l1cqPBrCt0IE8aALI&hl=ko&sa=X&ved=0CE0Q6AEwBmoVChMIj7jozvWKyAIVQjKICh2V_wim#v=onepage&q=Allocation%20Granularity%20Boundary&f=false)
  * [Windows Internals](https://books.google.co.kr/books?id=WZdCAwAAQBAJ&pg=PT1000&lpg=PT1000&dq=Allocation+Granularity+Boundary&source=bl&ots=niiLIgchtd&sig=7b350_oB5JbGM0DJP9QKS1V86zA&hl=ko&sa=X&ved=0CCsQ6AEwAjgKahUKEwiTsZXN94rIAhUHOogKHR_pCYY#v=onepage&q=Allocation%20Granularity%20Boundary&f=false)
