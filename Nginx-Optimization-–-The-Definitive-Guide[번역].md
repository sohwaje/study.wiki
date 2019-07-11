- 이 NGINX 최적화 가이드 문서는 PHP와 OS에 대한 성능 수정을 다루는 것이 아니라 전적으로 NGINX에 초점을 맞춘 것이다.

# NGINX를 최적화하는 12단계
## 1) 하드웨어 플랫폼을 신중하게 선택하자.
- 정적 파일 서비스만 하는 경우에는 대용량의 ram이나 고성능 CPU는 필요하지 않지만, 같은 서버에 php-fpm와 mysql을 사용한다면 더 고성능의 ram과 cpu가 필요할 것이다. 이것을 좌우하는 것은 트래픽이 얼마나 많은지에 달려 있다는 것을 명심하자.

## 2) nginx를 독립형(standalone) Nginx를 사용하고, 아파치를 위한 프록시(proxy)로는 사용하지 말자.
- 왜 nginx를 아파치를 위한 프록시로 사용하는가? 오늘 거의 모든 어플리케이션은 백엔드로 설치되는 아파치나 다른 웹서버가 없어도 nginx에서 완벽하게 작동한다. 만일 rewrite rules를 사용한다면, 시간이 좀 걸릴 수도 있겠지만, 우리가 얻을 성능은 예전에 기대한 수준을 넘어설 것이다. 도전하라.

## 3) 소스 코드에서 필요한 최소 모듈로 설치하자.
- nginx를 소스 컴파일 한다면, 우리가 정말로 필요한 것이 아닌 다른 것들을 갖지 않을 것이다.
- 그러나 rpm 또는 deb 파일을 사용할 때는 우리가 쓰지 않을 많은 확장 모듈과 설정들이 이미 많이 포함되어 있다. 
- 필요한 모듈만 쓰면, 메모리 사용량을 줄이고 서버의 성능을 향상시킬 수 있다.
- 주의해야 할 것은 추가적인 모듈이 필요할 대는 nginx를 다시 컴파일해야 할 수도 있다.

## 4) worker_process와 worker_connection 튜닝

worker_process : nginx가 처리할 수 있는 최대 동시 프로세스 수
- grep processor /proc/cpuinfo | wc -l = 8이면, worker_process 값을 8로 설정한다. 

worker_connection : nginx의 worker_process가 서비스 할 수 있는 최대 사용자 수
- 최대 사용자 수(max_clients) = worker_processes * worker_connections

## 5) 버퍼 사이즈 조정
이 설정은 아주 빈번한 읽기와 쓰기를 지양하기 위한 가장 중요한 설정들 중에 하나이다. 이 값을 너무 낮게 설정하면 nginx는 디스크에 Read/Write를 할 것이다. 성능 저하의 원인이 될 수 있다. Nginx 공식 문서에는 아래와 같이 설명되어 있다. 
`client_body_buffer_size 10K;`
- request body 사이즈가 설정한 버퍼 사이즈보다 작으면 전체 또는 일부 request body는 임시파일에 쓰여진다.
`client_header_buffer_size 1k;`
- 압도적으로 많은 요청도 1K 버퍼 크기면 충분하다.

`client_max_body_size 8m;`

`large_client_header_buffers 2 1k;`

## 6) timeout 설정
client_body_timeout 12;

client_header_timeout 12;

keepalive_timeout 15;

send_timeout 10;

client_body_timeout : 

client_header_timeout :

keepalive_timeout :

send_timeout :
## 7) Sendfile, tcp_nodelay and tcp_nopush
`sendfile` :
커널 수준에서 데이터 복사 이루러지기 때문에 사용자 공간으로부터, 또는 사용자 공간으로의 데이터 전송이 필요한 읽기/쓰기 조합보다 더 효율적이다.

`Tcp_nopush` : 이 옵션은 "sendfile"을 사용할 경우에만 활성화되며, 또한 이것은 TCP_CORK 소켓 옵션을 활성화시킨다. Nginx가 자신의 HTTP response head를 하나의 패킷에 담아 전송하게 한다. "sendfile"을 호출하기 전에 헤더를 미리 보내거나 처리량을 최적화를 위해 유용하다. 그러나 일부 케이스 특히, "cache systems"에서는 성능 저하 현상이 발생할 수도 있다.

`TCP_CORK` :
TCP_CORK가 소켓에서 활성화되면 버퍼가 고정 된 한도까지 채워질 때까지 데이터를 보내지 않는다. ACK를 수신하기 전까지 지정된 버퍼의 사이즈만큼 데이터를 누적한다. 


`Tcp_nodelay` : Nagle 알고리즘을 비활성화한다. 적은 양의 데이터를 실시간으로 자주 전송할 때 권장한다. keep-alive를 활성화 할 경우에만 동작한다.

`Nagle 알고리즘(혼잡 제어 알고리즘) :`
네트워크에서 패킷을 전송할 때 신뢰성 검증(3way handshake)으로 인한 네트워크 비용(대역폭, delay 등)을 최소화시키기 위한 알고리즘. 
버퍼에 데이터를 저장해두었다가 ACK를 수신하면 그때 한꺼번에 데이터를 전송한다. 또는, send_timeout이 지나면 데이터를 전송한다. 