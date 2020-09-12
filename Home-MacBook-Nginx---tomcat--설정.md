### 이슈

1. application 내 https만 사용하도록 내부 로직이 설계되어 있음
  - nginx ssl 설정시 proxy-pass 설정에서 http 로 연결되다 보니 redirect가 지속 발생하여 에러 발생
   - proxy-pass 설정을 https로 변경시 504 에러 발생
   - tomcat이 ssl 프로토콜에 대한 처리가 불가하여 발생하는 것으로 추정
