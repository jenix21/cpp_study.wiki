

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

