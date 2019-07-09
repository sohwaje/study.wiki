1. 설치 
- 필요한 모듈만 설치하여 nginx를 실행한다.

2. worker_processes 
- CPU CORE의 개수에 비례하여 설정한다. CORE가 4개이면 worker_processes = 4로 설정한다.
- 많은 수의 정적 파일을 사용하고 정적 파일의 사이즈가 가용 메모리보다 크면, worker_processes를 늘려서 디스크의 대역폭을 더 활용할 수도 있다.

3. worker_connections
- 각 worker process가 처리할 수 있는 연결 수를 설정하는 것이다. 
- "unlimit -n" 명령어로 이 값을 결정할 수 있다.(이 값을 수정하기 위해서는 /etc/security/limits.conf 파일을 수정해야 한다.)
- 최대 연결 사용자는 worker process와 worker connection를 곱하여 계산할 수 있다.(max_clients = worker_processes * worker_connections)
     
4. Buffers
- 이 값이 너무 작으면 NGINX는 read/write과 같은 I/O를 발생시키는 임시 파일 안에 upstream에서 발생하는 응답을 저장해야 하고, 트래픽이 많아지면 더 문제가 된다.
client_body_buffer_size 8K;
client_header_buffer_size 1k;
client_max_body_size 2m;
large_client_header_buffers 2 1k;

- client_body_buffer_size: client request body의 버퍼 사이즈를 지정한다. request body가 버퍼 크기보다 크면, 전체 request body 또는 일부를 임시 파일에 저장한다.
- client_header_buffer_size: client request header에 대한 header 버퍼 사이즈를 지정한다. 압도적으로 많은 요청의 경우도 "1K"면 충분하다.
