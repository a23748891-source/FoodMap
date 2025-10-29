# FitMatch (Spring Boot skeleton)

**IntelliJ → File → Open... → `pom.xml` 선택** 후 열면 바로 가져옵니다.

## 실행 전
- `src/main/resources/application.yml`에서 MySQL 설정 주석을 해제하고 값 채우세요.
- 현재 서비스들은 **스텁 구현**입니다(동작은 예외 발생). 구조 템플릿 용도입니다.

## 빌드/실행
```bash
mvn spring-boot:run
```
헬스 체크: `GET http://localhost:8080/api/health`
