> 서비스 배포를 위한 nginx, CI/CD를 위한 Jenkins 세팅을 진행했습니다.<br>
> 이 외의 MySQL, https 등의 세팅도 진행했지만, 해당은 생략하도록 하겠습니다.

<br><br>

## Jenkins
![image](https://user-images.githubusercontent.com/45550607/164693038-e1e7dca9-585b-425d-8c33-0ec4f38722e0.png)
- Frontend, Backend 개발 이벤트가 발생했을 때 새롭게 빌드 후 배포할 수 있도록 설정했습니다.
- 배포에 집중하지 않아도 도메인에서 개발 사항을 확인할 수 있도록 효율성을 높였습니다.

### Frontend
```
echo 'yarn intall start'
yarn install
cd ..
sudo chmod -R 777 frontend-project
cd frontend-project
sudo yarn build
echo 'yarn build done'
```

### Backend
```
echo 'backend build start'
sudo rm /var/lib/jenkins/workspace/backend-project/src/main/resources/application.properties
sudo cp /var/lib/jenkins/workspace/security-data/application.properties /var/lib/jenkins/workspace/backend-project/src/main/resources
./gradlew clean build -x test

### jar pid check ###

pid=$(ps -eaf | grep gratz-0.0.1-SNAPSHOT.jar | grep -v "grep" | grep -v $0 | awk '{print $2}')

if [[ $pid == "" ]]
then
 echo gratz-0.0.1-SNAPSHOT.jar is not running
else
 sudo kill -9 $pid
 echo gratz-0.0.1-SNAPSHOT.jar process killed forcefully, process id $pid.
fi

echo 'backend build end'
```

<br><br>

## Database 설정
- database new setting
  ```sql
  user mysql;
  select Host, User, Password from user;
  alter user 'root'@'localhost' identified with mysql_native_password by '<new-password>';
  flush privileges;
  exit;
  ```

- database new create user : root로 접속한 후에 진행
  ```sql
  create user '<new-user-name>'@'%' identified by '<new-user-password>';
  grant all privileges on *.* to <new-user-name>@'%';
  flush privileges;
  exit;
  ```

<br><br>

## Nginx
- nginx 세팅 값의 https를 발급한 certbot의 pem.key path를 작성합니다.
   ```
   ssl_certificate <fullchain-key-path>
   ssl_certificate_key <privkey-key-path>
   ```
- root 속성에 frontend build path를 작성합니다.