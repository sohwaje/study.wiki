[1]docker old version 삭제

$ sudo yum remove docker \
                  docker-client \
                  docker-client-latest \
                  docker-common \
                  docker-latest \
                  docker-latest-logrotate \
                  docker-logrotate \
                  docker-selinux \
                  docker-engine-selinux \
                  docker-engine

[2]SET UP THE REPOSITORY

$ yum install -y yum-utils \
  device-mapper-persistent-data \
  lvm2

$ yum-config-manager \
    --add-repo \
    https://download.docker.com/linux/centos/docker-ce.repo

[3]INSTALL DOCKER CE

$ yum install docker-ce

$ systemctl start docker 

$ systemctl enable docker 

[4]Tomcat BASE IMAGE CREATE AND COMMIT
- Base 이미지에 톰캣 설치
- 톰캣 베이스 이미지 commit

$ docker commit $CONTAINER_ID my_image/centos_httpd 

[5] Dockerfile CREATE (/root/docker)

FROM tomcat7  #TOMCAT BASE IMAGE

ENV CATALINA_HOME /home/sigongweb/tomcat7/instance01

ENV PATH $CATALINA_HOME/bin:$PATH

EXPOSE 8080

CMD ["catalina.sh", "run"]

[6] 도커 빌드

$ docker build -t $TOMCAT_BASE_IMAGE /root


[7] 빌드된 이미지 실행
- 옵션 : -v 호스트디렉토리/:/컨테이너디렉토리(마운트 시 호스트 데이터가 기준이 된다.)

$ docker run -d -p 8080:8080 -v /webapps/instance01.war/:/home/sigongweb/webapps/instance01/instance01.war tomcat_server7

- 멀티 볼륨 공유

$ docker run -d -p 8081:8080 -v /webapps/instance02.war/:/home/sigongweb/webapps/instance01/instance01.war -v /data/logs1:/home/sigongweb/tomcat7/instance01/logs -v /data/conf1:/home/sigongweb/tomcat7/instance01/conf tomcat_server7 

- 실행 중인 도커 인스턴스에 표준입출력으로 접속하기

$ docker exec -it $CONTAINER /bin/bash

- HOST -> container로 파일 및 디렉토리 복사

$ docker container cp edubanktomcat7.tar.gz 5aa72617d449:/home

- Container -> HOST로 파일 및 디렉토리 복사

$ docker cp [container name]:[container 내부 경로] [host 파일경로]


- Volume 정보 확인

$ docker volume ls

$ docker volume inspect {volume_id or volume_name}

- 실행이 중지된 컨테이너 삭제

$ docker rm `docker ps -a -q`
