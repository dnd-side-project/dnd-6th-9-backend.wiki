> 기본적인 AWS 세팅을 진행했습니다. <br>
> Gratz 팀만의 AWS 계정을 생성해, 인스턴스부터 모든 과정을 진행했습니다.

<br><br>

### EC2 Instance 생성
![image](https://user-images.githubusercontent.com/45550607/164404784-571ebedd-6aba-4e20-84cc-3899deb63745.png)

- 기존 인스턴스 유형 t2.micro로 진행했으나, Jenkins를 이용한 CI/CD 과정을 진행하며 CPU 과부하로 인한 진행의 어려움을 확인해 t3.medium으로 재설정했습니다.

![image](https://user-images.githubusercontent.com/45550607/164646133-484d65c7-abc2-41bb-8a12-b12235e00006.png)

<br><br>

### S3 Bucket 생성
![image](https://user-images.githubusercontent.com/45550607/164683385-a0bacefa-0674-4f0d-8ccf-b0a63b358a81.png)

- 서비스 내의 이미지 데이터를 활용할 수 있도록 S3 Bucket을 생성했습니다. 관련된 Policy를 설정했습니다.
