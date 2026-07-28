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

### 2. SQLite에서 MySQL로 데이터베이스 전환

