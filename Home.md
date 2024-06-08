# CLNEWZE

## 소개
CLNEWZE는 Classic, Newage, Jazz를 합친 이름으로, 다양한 장르의 음악을 즐길 수 있는 플랫폼입니다. 이 프로젝트는 풀스택 개발자의 역량을 향상시키고, 운영 경험을 쌓기 위해 기획되었습니다.

## 개발 목적
- 프론트엔드, 백엔드, 서버 DevOps를 모두 익히고, 풀스택 개발자로서의 역량을 향상시키기 위함
- 실제 운영을 통해 개발자로서의 내공을 쌓기 위한 연습용 프로젝트

## 주요 기능
- **음악 검색 및 재생**: 사용자 친화적인 인터페이스를 통해 다양한 음악을 검색하고 재생할 수 있습니다.
- **관리자 페이지**: 관리자 전용 인터페이스를 통해 음악 데이터와 사용자 관리 기능 제공
- **실시간 업데이트**: SSE 및 WebSocket을 활용한 실시간 데이터 업데이트

## 프로젝트 구조
### 베타버전 Infra
```
nginx 서버 -----> 베타버전 서비스 서버 (사용자 서버, 관리자 서버, DB)
```

### 실제 서비스 Infra 예상 1안
```
nginx 서버
  -> 사용자 프론트/백엔드 서버 2대 <-> NAS 서버
  -> 관리자 프론트/백엔드 서버 1대 <-> NAS 서버
```

## 사용 기술 스택
- **프론트엔드**: React, React-Query, Redux, Recoil, JavaScript, TypeScript, SCSS/SASS, HTML, Reactstrap
- **백엔드**: Java, Spring Boot 3.0.3, MyBatis, JWT
- **DB**: MySQL
- **App**: React Native
- **Infra**: AWS, Route 53, SSL
- **Other**: SSE, WebSocket, SEO

## 프로젝트 설치 및 실행
### 요구 사항
- Docker
- Docker Compose

### 설치
```bash
git clone https://github.com/clnewze/CLNEWZE_Beta.git
cd CLNEWZE_Beta
docker-compose up --build
```

### 서비스 중지
```bash
docker-compose down
```

## 기여 방법
1. 저장소를 포크하고 클론합니다:
    ```bash
    git clone https://github.com/your-username/CLNEWZE_Beta.git
    cd CLNEWZE_Beta
    ```

2. 새로운 브랜치를 생성하고 작업합니다:
    ```bash
    git checkout -b feature-branch
    ```

3. 변경 사항을 커밋하고 푸시합니다:
    ```bash
    git commit -m "Add new feature"
    git push origin feature-branch
    ```

4. 풀 리퀘스트를 생성합니다.

## 감사의 인사
- [goni9071](https://github.com/goni9071), [@Joon1313](https://github.com/Joon1313)
- 이 프로젝트에 기여해주신 모든 분들께 감사드립니다.

## 추가 정보
- [프로젝트 위키](https://github.com/clnewze/CLNEWZE_Beta/wiki)
- [이슈 추적기](https://github.com/clnewze/CLNEWZE_Beta/issues)

---

이 홈 페이지를 기반으로 프로젝트 위키를 작성해 주세요. 필요한 추가 정보나 수정 사항이 있으면 언제든지 알려주세요!