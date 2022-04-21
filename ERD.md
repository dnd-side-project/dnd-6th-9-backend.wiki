> Database는 관계형을 사용했으며, CRUD가 있는 Table과 사전에 미리 등록된 Metadata를 갖는 Table로 분리됩니다.<br>
> 자세한 설명은 ERD 구조 밑에 첨부되어있습니다.

![image](https://user-images.githubusercontent.com/45550607/164385806-09e49606-ad95-4f9f-aff0-e4d0d7522097.png)

- CRUD Table
   - User : 서비스를 사용하는 사용자에 대한 정보입니다. user_id는 Oauth 데이터를 기반으로 합니다.
   - LoginLog : 온보딩 및 각종 로그인 카운트 이벤트를 위한 정보로, 확장성을 고려했습니다.
   - Event : 축하 단위를 생성하는 단위로, 데이터를 받아야 하는 항목으로 구성했습니다.
   - Message : 이벤트 내에 작성하는 축하 문구로 D-Day에 맞춰 작성/공개에 핵심이 있습니다.
   - MessageLog : 축하받는 주인공이 열람했는지를 확인합니다.
   - Scrap : 사용자 지정으로 저장하고 싶은 이벤트를 확인합니다.

- Metadata Table
   - CommonCode : 공통코드의 대분류입니다.
   - Code : 공통코드의 소분류입니다.
   - Gift : 이벤트 별 다양한 테마 구성용품입니다.