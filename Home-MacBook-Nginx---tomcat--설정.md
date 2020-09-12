### 이슈

1. application 내 https만 사용하도록 내부 로직이 설계되어 있음
  - nginx ssl 설정시 proxy-pass 설정에서 http 로 연결되다 보니 redirect가 지속 발생하여 에러 발생
