> 팀원 전체 회의로 `.com` 도메인은 유료로 진행되어, 3개월 무료 호스팅인 `freenom`을 활용해 진행했습니다.<br>
> 진행한 domain은 `gratz6.tk`로 gratz 서비스에 참여한 6명을 의미하고 있습니다.

<br><br>

### freenom에서 domain 발급
![image](https://user-images.githubusercontent.com/45550607/164685065-25e69e9d-4b21-4069-848d-52d6f62b423f.png)
- 원하는 Domain을 검색해 중복을 피해 등록합니다.
- 해당 Domain에 대해서 설정만하면 사용할 수 있습니다.

<br><br>

### Route 53 호스팅 영역 생성
![image](https://user-images.githubusercontent.com/45550607/164689621-d6a33597-f523-42c4-8026-f7cb33b5de1e.png)
- 현재 선택한 domain으로 호스팅 영역을 생성합니다.
- 생성 당시에 나오는 `값/트래픽 라우팅 대상`을 활용할 것입니다.

<br><br>

### freenom에서 Route 53 값 Nameservers 설정
![image](https://user-images.githubusercontent.com/45550607/164688000-58e5d0ef-9b90-45ea-aa91-5b1647002812.png)
- Nameservers에 값을 넣으면, 24시간 이내에 적용됩니다.
- Gratz.tk의 경우에는 1시간 정도만에 바로 적용되었습니다.