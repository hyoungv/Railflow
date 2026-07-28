# RailFlow

Flask 기반 기차 예매 서비스를 AWS 환경에 배포하고,  
향후 트래픽 증가에 따라 자동 확장할 수 있도록 구성하는 프로젝트입니다.

## 프로젝트 목표

- 기차 조회 및 예약 서비스 구현
- SQLite 기반 애플리케이션을 MySQL 환경으로 전환
- AWS EC2와 RDS를 활용한 웹 서비스 배포
- Gunicorn과 Nginx를 이용한 운영 환경 구성
- 향후 ALB 및 Auto Scaling을 적용하여 확장 가능한 구조 구현

---

## 주요 기능

- 회원가입 및 로그인
- 열차 조회
- 열차 예약
- 예약 내역 조회
- 예약 취소
- 관리자 열차 관리
- 서버 상태 확인을 위한 Health Check

---

## 기술 스택

### Backend

- Python
- Flask
- Flask-SQLAlchemy
- Gunicorn

### Database

- SQLite
- MySQL
- Amazon RDS

### Infrastructure

- AWS EC2
- AWS RDS
- Nginx
- systemd

---

## 프로젝트 진행 과정

### 1. Flask 기차 예매 서비스 개발

초기에는 Flask와 SQLite를 이용하여 기차 예매 서비스의 기본 기능을 구현했습니다.

구현한 기능은 다음과 같습니다.

- 회원가입
- 로그인 및 로그아웃
- 열차 검색
- 열차 예약
- 예약 취소
- 관리자 열차 등록 및 관리

초기 구조는 다음과 같습니다.

```text
Client
  ↓
Flask
  ↓
SQLite
```

### 2. SQLite에서 MySQL로 데이터베이스 전환

초기에는 SQLite를 사용했지만, AWS 환경에서 여러 EC2 인스턴스가 동일한 데이터를 사용하려면 외부 데이터베이스가 필요했습니다.

따라서 SQLite를 MySQL 기반의 Amazon RDS로 전환했습니다.

기존의 sqlite3 방식 대신 SQLAlchemy ORM을 적용했습니다.

생성한 주요 모델은 다음과 같습니다.

- User
- Train
- Booking

### 3. 환경변수 분리

데이터베이스 정보와 Flask Secret Key를 코드에 직접 작성하지 않고 .env 파일로 분리했습니다.
.env 파일은 Github에 업로드되지 않도록 .gitignore에 추가했습니다.

### 4. 프로젝트 의존성 관리

EC2에서도 동일한 Python 패키지를 설치할 수 있도록 requirements.txt를 생성했습니다.

### 5. AWS EC2 배포

Ubuntu 기반 EC2 인스턴스를 생성하고 Flask 프로젝트를 업로드했습니다.
Python 가상환경을 생성한 후 프로젝트 의존성을 설치했습니다.

### 6. Amazon RDS 연동

MySQL 기반 Amazon RDS 인스턴스를 생성했습니다.
EC2에서 RDS에 접속할 수 있도록 RDS 보안 그룹의 3306번 포트를 EC2 보안 그룹에 허용했습니다.

### 7. Gunicorn 적용

Flask의 기본 개발 서버 대신 운영용 WSGI 서버인 Gunicorn을 적용했습니다.
Health Check 요청을 통해 Gunicorn의 정상 동작을 확인했습니다.

### 8. systemd 서비스 등록

SSH 연결을 종료해도 Gunicorn이 계속 실행되고, EC2 재부팅 시 자동으로 시작되도록 systemd 서비스로 등록했습니다. 

### 9. Nginx Reverse Proxy 구성

Nginx가 외부의 HTTP 요청을 받은 뒤 내부 Gunicorn 서버로 전달하도록 Reverse Proxy를 구성했습니다.

### 현재 아키텍처

```text
사용자 브라우저

    Nginx : 80

  Gunicorn : 8000

  Flask Application

  Amazon RDS MySQL
```

Gunicorn은 외부에 직접 노출하지 않고 127.0.0.1:8000에서 실행되며, 외부 요청은 Nginx가 전달합니다.

### 트러블 슈팅
