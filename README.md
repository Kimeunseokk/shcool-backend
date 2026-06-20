# 스쿨투데이 (School-Today) - Backend

> 학생들을 위한 커뮤니티 앱 **스쿨투데이**의 REST API 서버입니다.
> 기존 Flutter + Firebase 기반 앱의 백엔드를 Spring Boot로 재구성한 프로젝트입니다.

---

## 프로젝트 개요

스쿨투데이는 학생들이 학교생활, 학습, 커뮤니티 활동을 한 곳에서 관리할 수 있는 모바일 앱입니다.
이 레포지토리는 Flutter 프론트엔드와 통신하는 REST API 백엔드 서버입니다.

---

## 기술 스택

| 분류 | 기술 |
|------|------|
| Language | Java 21 |
| Framework | Spring Boot 3.3.0 |
| Security | Spring Security + JWT |
| ORM | Spring Data JPA (Hibernate) |
| Database | MySQL |
| Build | Gradle |

---

## 주요 기능

### 구현 완료
- [x] 회원가입 / 로그인 (JWT 인증)
- [x] BCrypt 비밀번호 암호화
- [x] JWT 토큰 기반 Stateless 인증

### 구현 예정
- [ ] 커뮤니티 게시판 CRUD (7개 카테고리)
  - 연애 / 패션·뷰티 / 게임 / MBTI / 영화·애니 / 스터디·진로 / 고민
- [ ] 댓글 기능
- [ ] 1:1 채팅
- [ ] 스케줄 / 할일 관리
- [ ] 스터디 플래너 (캘린더)
- [ ] 입시 정보
- [ ] 급식 정보
- [ ] 알림

---

## API 명세

### Auth

| Method | URL | 설명 | 인증 필요 |
|--------|-----|------|----------|
| POST | `/api/auth/register` | 회원가입 | X |
| POST | `/api/auth/login` | 로그인 | X |

#### POST /api/auth/register
```json
// Request
{
  "email": "user@example.com",
  "password": "12345678",
  "nickname": "닉네임",
  "school": "OO고등학교"
}

// Response
{
  "token": "eyJhbGci...",
  "userId": 1,
  "email": "user@example.com",
  "nickname": "닉네임",
  "school": "OO고등학교",
  "profileImageUrl": null
}
```

#### POST /api/auth/login
```json
// Request
{
  "email": "user@example.com",
  "password": "12345678"
}

// Response
{
  "token": "eyJhbGci...",
  "userId": 1,
  "email": "user@example.com",
  "nickname": "닉네임",
  "school": "OO고등학교",
  "profileImageUrl": null
}
```

> 인증이 필요한 API는 요청 헤더에 아래와 같이 토큰을 포함해야 합니다.
> ```
> Authorization: Bearer {token}
> ```

---

## 프로젝트 구조

```
src/main/java/com/schooltoday/
├── SchoolTodayApplication.java
├── config/
│   ├── SecurityConfig.java        # Spring Security 설정
│   └── GlobalExceptionHandler.java
├── security/
│   ├── JwtUtil.java               # JWT 생성 및 검증
│   └── JwtAuthenticationFilter.java
├── controller/
│   └── AuthController.java
├── service/
│   ├── AuthService.java
│   └── UserDetailsServiceImpl.java
├── repository/
│   └── UserRepository.java
├── entity/
│   └── User.java
└── dto/
    ├── AuthRequest.java
    └── AuthResponse.java
```

---

## 로컬 실행 방법

### 사전 준비
- Java 21
- MySQL
- Gradle

### 1. 데이터베이스 생성
```sql
CREATE DATABASE capstone;
```

### 2. application.yml 설정
```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/capstone
    username: root
    password: your_password
```

### 3. 서버 실행
```bash
./gradlew bootRun
```

서버가 실행되면 `http://localhost:8080` 으로 접근할 수 있습니다.

---

## 관련 레포지토리

- **Flutter 앱 (프론트엔드)**: [capstone](https://github.com/kimeunseokk/capstone)