## 원우민

시스템 엔지니어를 준비하고 있습니다. 웹 백엔드로 시작했는데, 코드가 돌아가는 서버 쪽에 더 관심이 생겨 방향을 정했습니다.

자세한 내용은 [포트폴리오](https://wonwoomin-portfolio.com)에 정리해 두었습니다. 이 사이트는 AWS S3와 CloudFront에 직접 올려 운영합니다.

### 프로젝트

**[제로 트러스트 기반 IoT 엣지 보안 시스템](https://github.com/hanium-iot-security/iot-edge-zero-trust)** (5인 팀, 팀장)

2026년 4월 ~ 11월, 한이음 드림업 장려상

이상한 통신을 보내는 IoT 기기를 찾아 차단하는 Raspberry Pi 서버입니다. 저는 주로 서버 운영을 맡았습니다.

- 재부팅해도 서비스가 알아서 켜지도록 systemd에 등록, 실제로 재부팅해 8개 서비스가 모두 켜지는 것까지 확인
- CPU, 메모리, 온도 같은 서버 상태 수집
- iptables로 기기를 차단하고 해제하는 기능 구현, ESP32를 실제로 막고 풀면서 MQTT, HTTP, UDP, ICMP 통신 확인
- 재부팅 뒤 시계가 8시간 건너뛰던 문제 해결 ([기록](https://wonwoomin-portfolio.com/#ntp))

**[키즈카페 안전 모니터링](https://github.com/kidcafe-safety-ai/kidcafe-safety-monitoring)** (3인 팀, 백엔드)

2026년 4월 ~ 10월, 한이음 드림업 장려상

카메라 영상에서 어린이의 위험 상황을 찾아 관리자에게 보여주는 서비스입니다. FastAPI 서버를 만들고 Docker Compose로 배포했습니다. DB 백업과 복원 도구도 만들었습니다.

### 그 밖의 프로젝트

- Burst Shield: 수강신청 때 몰리는 접속을 나눠 처리하는 팀 설계안. 부하 분산 담당, 교내 창업아이디어 경진대회 대상
- KnockKnock: 노트로 빈칸 퀴즈를 만들어 복습하는 웹 서비스. 노트 API와 S3 이미지 업로드 개발
- 모두잇: 자기계발 루틴 앱. 백엔드 서버를 Docker로 빌드해 Cloudtype에 배포
- 용인대 스포츠·웰니스연구센터 홈페이지: Vue로 화면 개발

### 기술

- 운영체제: Linux(Raspberry Pi OS), Bash, systemd
- 네트워크: TCP/IP, SSH, MQTT, iptables
- 클라우드, 컨테이너: AWS(S3, CloudFront), Docker, Docker Compose
- 언어, 프레임워크: Python, Java, FastAPI, Spring Boot
- 데이터베이스: MySQL, MariaDB, SQLite

### 자격증

<a href="https://www.credly.com/badges/f4435274-7c1e-48f2-b586-c5bd9a40163a/public_url"><img src="https://images.credly.com/size/220x220/images/0e284c3f-5164-4b21-8660-0d84737941bc/image.png" width="90" alt="AWS Certified Solutions Architect - Associate"></a>

AWS Certified Solutions Architect - Associate, 네트워크관리사 2급, 리눅스마스터 2급, 정보처리기사

### 논문

ACK 2026(한국정보처리학회) 논문 2편 게재, 공저
