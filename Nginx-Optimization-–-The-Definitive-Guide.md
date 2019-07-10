- 이 NGINX 최적화 가이드 문서는 PHP와 OS에 대한 성능 수정을 다루는 것이 아니라 전적으로 NGINX에 초점을 맞춘 것이다.

# NGINX를 최적화하는 12단계
1) 하드웨어 플랫폼을 신중하게 선택하자.
- 정적 파일 서비스만 하는 경우에는 대용량의 ram이나 고성능 CPU는 필요하지 않지만, 같은 서버에 php-fpm와 mysql을 사용한다면 더 고성능의 ram과 cpu가 필요할 것이다. 이것을 좌우하는 것은 트래픽이 얼마나 많은지에 달려 있다는 것을 명심하자.

2) 독립형(standalone) Nginx를 사용하고, 아파치를 위한 프록시(proxy)로 nginx을 사용하면 안 된다.
- 왜 nginx를 아파치를 위한 프록시로 사용하는가? 오늘 거의 모든 어플리케이션은 백엔드로 설치되는 아파치나 다른 웹서버가 없어도 nginx에서 완벽하게 작동한다. 만일 rewrite rules를 사용한다면, 시간이 좀 걸릴 수도 있겠지만, 우리가 얻을 성능은 예전에 기대한 수준을 넘어설 것이다. 도전하라.

3) 소스 코드에서 필요한 최소 모듈로 설치한다.
- nginx를 소스 컴파일 한다면, 우리가 정말로 필요한 것이 아닌 다른 것들을 갖지 않을 것이다.
- 그러나 rpm 또는 deb 파일을 사용할 때는 우리가 쓰지 않을 많은 확장 모듈과 설정들이 이미 많이 포함되어 있다. 
- 필요한 모듈만 쓰면, 메모리 사용량을 줄이고 서버의 성능을 향상시킬 수 있다.
- 주의해야 할 것은 추가적인 모듈이 필요할 대는 nginx를 다시 컴파일해야 할 수도 있다.

4) worker_process와 worker_connection 튜닝

worker_process : nginx가 처리할 수 있는 최대 동시 프로세스 수
- grep processor /proc/cpuinfo | wc -l = 8이면, worker_process 값을 8로 설정한다. 

worker_connection : nginx의 worker_process가 서비스 할 수 있는 최대 사용자 수
- 최대 사용자 수(max_clients) = worker_processes * worker_connections

5) 버퍼 사이즈 조정
이 설정은 아주 빈번한 읽기와 쓰기를 지양하기 위한 가장 중요한 설정들 중에 하나이다. 이 값을 너무 낮게 설정하면 nginx는 디스크에 Read/Write를 할 것이다. 성능 저하의 원인이 될 수 있다. Nginx 공식 문서에는 아래와 같이 설명되어 있다. 

`client_body_buffer_size 10K;`
- 
`client_header_buffer_size 1k;`
- 압도적으로 많은 요청도 1K 버퍼 크기면 충분하다.

client_max_body_size 8m;

large_client_header_buffers 2 1k;


- client_body_buffer_size : request body 사이즈가 설정한 버퍼 사이즈보다 작으면 전체 또는 일부 request body는 임시파일에 쓰여진다.
- client_header_buffer_size : 
- client_max_body_size
- large_client_header_buffers