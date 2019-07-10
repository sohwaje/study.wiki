http://www.lifelinux.com/how-to-optimize-nginx-for-maximum-performance/
위 문서를 대충 번역한 것.

# 1. 설치 
- 필요한 모듈만 설치하여 nginx를 실행한다.

# 2. worker_processes 
- CPU CORE의 개수에 비례하여 설정한다. CORE가 4개이면 worker_processes = 4로 설정한다.
- 많은 수의 정적 파일을 사용하고 정적 파일의 사이즈가 가용 메모리보다 크면, worker_processes를 늘려서 디스크의 대역폭을 더 활용할 수도 있다.

# 3. worker_connections
- 각 worker process가 처리할 수 있는 연결 수를 설정하는 것이다. 
- "unlimit -n" 명령어로 이 값을 결정할 수 있다.(이 값을 수정하기 위해서는 /etc/security/limits.conf 파일을 수정해야 한다.)
- 최대 연결 사용자는 worker process와 worker connection을 곱한 값이다. 
`max_clients = worker_processes * worker_connections`
     
# 4. Buffers
- 이 값이 너무 작으면 NGINX는 read/write과 같은 I/O를 발생시키는 임시 파일 안에 upstream에서 발생하는 응답을 저장해야 하고, 트래픽이 많아지면 더 문제가 된다.

`client_body_buffer_size 8K;`
client request body의 버퍼 사이즈를 지정한다. request body가 버퍼 크기보다 크면, 전체 request body 또는 일부를 임시 파일에 저장한다.

`client_header_buffer_size 1k;`
client request header에 대한 header 버퍼 사이즈를 지정한다. 압도적으로 많은 요청의 경우도 "1K"면 충분하다.

`client_max_body_size 2m;`
client request header의 Content-Length에 표시되는 body size. 주어진 body size가 지정한 크기보다 크면 nginx는 “Request Entity Too Large”를 반환한다. 최대 업로드 사이즈 설정과 관련되어 있다.

`large_client_header_buffers 2 1k;`
대규모 client request header를 읽기 위해 사용되는 버퍼의 최대 개수와 사이즈. 하나의 버퍼 사이즈보다 더 큰 요청 라인(request line)을 받으면 nginx는 “Request URI too large”를 반환한다. request의 가장 긴 header 클라이언트도 하나의 버퍼 사이즈보다 더 커는 안 된다. 그렇게 되면, 클라이언트는 "Bad request" 오류를 수신한다. 

# 5. 서버 성능을 개선하고 클라이언트를 cut하기 위해 timeout을 조절해야 한다.

`client_body_timeout   10;`
클라이언트 요청(request body)에 대한 읽기 timeout을 설정한다. 여기에 설정된 시간이 지나고 나서 클라이언트가 요청하면 nginx는 “Request time out” 을 반환한다.
`client_header_timeout 10;`

`keepalive_timeout     15;`
첫 번째 매개변수는 클라이언트와 연결하는 "keep-alive"에 대한 timeout을 지정한다. 여기에 설정된 시간이 지나면 서버는 연결을 닫는다. 
두 번재 매개변수는 "keep-alive" 헤더에 timeout=time 형식으로 시간을 지정할 수 있다. 이 헤더는 일부 브라우저가 연결을 닫도록 만들어서 서버가 직접 연결을 끊지 않도록 한다. 이 파라미터가 없으면 nginx는 Keep-Alive header(이것이 연결을 "keep-alive"하게 만드는 것은 아니다)를 보내지 않는다.

`send_timeout          10;`
이 설정은 전체 transfer of answer에 대한 것이 아니라 읽기에 대한 두 개의 operation 사이에 해당되는 것이다. 여기에 설정된 시간동안 클라이언트가 아무것도 하지 않으면, nginx는 연결을 종료시킨다.

# 6. Access Logs

- 기본적으로 nginx는 매 요청을 로깅 목적으로 디스크에 파일로 기록한다. 로그를 다른 목적으로 사용하지 않는다면, 이 기능을 끌 수 있다.

`access_log off;`


# 7. Gzip
- 콘텐츠를 클라이언트에 전달하기 전에 Gzip으로 압축한다. 이것은 사이트를 빠르게 하기 위한 간단하고 효과적인 방법이다.

`gzip             on;`

`gzip_comp_level  2;`

`gzip_min_length  1000;`

`gzip_proxied     expired no-cache no-store private auth;`

`gzip_types       text/plain application/xml;`

`gzip_disable     "MSIE [1-6]\.";`

# 8. Caching static files(정적 파일 캐시)
- 최종 사용자 응답 시간의 80%는 front-end에서 소비된다. 이 시간의 대부분은 페이지(이미지, 스크립트, 플래시, 스타일시트 등)를 다운로하는 데 쓰여진다. component의 수를 줄이면 페이지를 제공하는데 필요한 HTTP 요청을 감소시킨다. 아래 예제는 nginx에서 정적 파일을 캐시하기 위한 설정이다. 
> location ~* "\.(js|ico|gif|jpg|png|css|html|htm|swf|htc|xml|bmp|cur)$" {

>root	/home/site/public_html;

>add_header Pragma "public";

>add_header Cache-Control "public";

>expires     3M;

>access_log  off;

>log_not_found off;

>}

# 9. KeepAlive
- keepalive는 여러 요청을 동일한 TCP/IP 연결을 통해 보낼 수 있도록 한다. 많은 정적 페이지, 많은 이미지들을 서비스하고 있을 때 서버의 속도를 향상시킬 수 있다. keepalive를 켜두는 것이 경험상 성능에 좋다. nginx는 기본적으로 keepalive_timeout 값이 매우 높다. 10~20초 정도를 추천한다.

`keepalive_timeout 15`

# 10. 최적의 nginx 설정
- 가장 훌륭한 nginx configuration을 하려면 다음 사이트를 방문해보라. http://wiki.nginx.org/Pitfalls