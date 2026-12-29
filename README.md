## 원우민

**시스템 엔지니어 지원** · [포트폴리오](https://wonwoomin-portfolio.com)

2024년 7월 동아리 AI Service Lab에서 Java와 Spring으로 웹 백엔드를 만들기 시작했습니다. 만든 것이 실제로 쓰이는 게 재미있었는데, LLM이 발전하는 것을 보면서 코드 작성보다 **코드가 돌아가는 서버의 구조와 흐름**에 더 관심이 생겼습니다. 정보처리기사를 공부하면서 여러 용어와 그 구조를 배우는 것도 좋아서 **시스템 엔지니어**로 방향을 정했습니다.

방향을 정한 뒤에는 기본이 되는 CS부터 다시 공부했습니다. 운영체제 강의를 듣고 **리눅스, 네트워크, AWS** 자격증을 땄습니다. 5인 팀으로 한 IoT 보안 프로젝트에서는 **Raspberry Pi 서버의 설치부터 운영까지** 맡았고, 포트폴리오 사이트도 AWS S3와 CloudFront에 직접 올려 운영합니다.

앞으로는 **큰 데이터센터의 서버를 직접 만지고 다뤄 보고 싶습니다.** 직접 해 보는 것만큼 와닿는 것은 없다고 생각합니다. 현장에서 배우며 지식과 기반을 넓혀 가겠습니다.

### 프로젝트

| 기간 | 프로젝트 | 맡은 일 | 수상 |
| --- | --- | --- | --- |
| 2026.04 ~ 2026.11 | [제로 트러스트 IoT 보안 서버](https://github.com/hanium-iot-security/iot-edge-zero-trust) | 팀장, 서버 운영과 방화벽 | **한이음 드림업 장려상** |
| 2026.04 ~ 2026.10 | [키즈카페 안전 모니터링](https://github.com/kidcafe-safety-ai/kidcafe-safety-monitoring) | FastAPI 서버, Docker 배포, DB 백업 | **한이음 드림업 장려상** |
| 2025.12 ~ 2026.01 | [KnockKnock](https://github.com/202178038/knockknock-server) (빈칸 퀴즈 학습 노트) | 노트 API, S3 이미지 업로드 | |
| 2025년 2학기 | Burst Shield (수강신청 부하 분산 설계안) | 부하 분산 담당 | **교내 창업아이디어 경진대회 대상** |
| 2025.07 ~ 2025.08 | 모두잇 (자기계발 루틴 앱) | Docker 빌드, Cloudtype 배포 | |
| 2025.02 ~ 2025.04 | 용인대 스포츠·웰니스연구센터 홈페이지 | Vue 화면 개발 | |

### IoT 보안 서버에서 한 일

이상한 통신을 보내는 IoT 기기를 찾아 차단하는 Raspberry Pi 서버입니다.

- **자동 시작:** systemd에 등록하고, 재부팅해 **8개 서비스가 모두 켜지는 것**까지 확인
- **모니터링:** CPU, 메모리, 디스크, 온도, 네트워크 사용량 수집
- **차단:** iptables로 ESP32를 막고 풀면서 MQTT, HTTP, UDP, ICMP 통신 확인
- **장애 해결:** 재부팅 뒤 **시계가 8시간 건너뛰던 문제** ([기록](https://wonwoomin-portfolio.com/#ntp))

### 기술

| 분야 | 기술 |
| --- | --- |
| 운영체제 | ![Linux](https://img.shields.io/badge/Linux-333333?style=flat-square&logo=linux&logoColor=white) ![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white) ![systemd](https://img.shields.io/badge/systemd-30363D?style=flat-square&logo=systemd&logoColor=white) |
| 네트워크 | ![TCP/IP](https://img.shields.io/badge/TCP%2FIP-1F6FEB?style=flat-square) ![SSH](https://img.shields.io/badge/SSH-1F6FEB?style=flat-square) ![iptables](https://img.shields.io/badge/iptables-1F6FEB?style=flat-square) ![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white) |
| 클라우드 | ![AWS S3](https://img.shields.io/badge/AWS_S3-569A31?style=flat-square) ![AWS CloudFront](https://img.shields.io/badge/AWS_CloudFront-8C4FFF?style=flat-square) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) |
| 백엔드 | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Java](https://img.shields.io/badge/Java-E76F00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) |
| 데이터베이스 | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) |

### 자격증

<a href="https://www.credly.com/badges/f4435274-7c1e-48f2-b586-c5bd9a40163a/public_url"><img src="https://images.credly.com/size/220x220/images/0e284c3f-5164-4b21-8660-0d84737941bc/image.png" width="90" alt="AWS Certified Solutions Architect - Associate"></a>

| 취득 | 자격증 |
| --- | --- |
| 2026.12 | AWS Certified Solutions Architect - Associate |
| 2026.12 | 네트워크관리사 2급 |
| 2026.10 | 리눅스마스터 2급 |
| 2026.06 | 정보처리기사 |

### 논문

ACK 2026(한국정보처리학회) 논문 2편 게재, 공저
