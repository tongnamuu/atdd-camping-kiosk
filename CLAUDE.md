# atdd-camping-kiosk

## 개요
캠핑장 매점·비품 대여를 위한 POS 키오스크 애플리케이션.
Spring Boot 3.2 + Thymeleaf 기반 웹 UI를 제공하며, 외부 관리자 서비스·결제 서비스와 연동한다.

## 빌드 및 실행

> **주의**: Java 17 필수 (Lombok 애너테이션 프로세서가 Java 25에서 동작하지 않음)

```bash
# 빌드 (Java 17)
JAVA_HOME=/Users/rook/Library/Java/JavaVirtualMachines/temurin-17.0.16/Contents/Home \
  ./gradlew bootJar -x test --no-daemon

# 로컬 실행 (관리자 서비스·결제 서비스가 구동 중이어야 함)
JAVA_HOME=... ./gradlew bootRun
```

서버가 **포트 8080**에서 기동된다. UI: http://localhost:8080

## Docker

```bash
# 이미지 빌드 및 실행
docker build -t atdd-kiosk .
docker run -p 8080:8080 \
  -e KIOSK_ADMIN_BASE_URL=http://host.docker.internal:9000 \
  -e KIOSK_PAYMENT_BASE_URL=http://host.docker.internal:9090 \
  atdd-kiosk

# docker compose (테스트 환경 전체)
# atdd-camping-tests/infra/docker-compose.yml 참조
```

## API

| 메서드 | 경로 | 설명 |
|--------|------|------|
| `GET`  | `/api/products` | 상품 목록 조회 |
| `POST` | `/api/payments` | 결제 생성 |
| `POST` | `/api/payments/confirm` | 결제 승인 및 판매 확정 |

### 결제 생성
```json
POST /api/payments
{
  "items": [
    { "productId": 2, "productName": "장작팩", "unitPrice": 10000, "quantity": 2 }
  ],
  "paymentMethod": "CARD"
}

// 응답
{ "success": true, "message": "결제 생성 성공",
  "paymentKey": "pay_xxx", "orderId": "ord_xxx", "amount": 20000 }
```

### 결제 승인
```json
POST /api/payments/confirm
{
  "paymentKey": "pay_xxx",
  "orderId": "ord_xxx",
  "amount": 20000,
  "items": [
    { "productId": 2, "productName": "장작팩", "unitPrice": 10000, "quantity": 2 }
  ]
}

// 응답
{ "success": true, "message": "결제 성공",
  "transactionId": "pay_xxx", "paidAmount": 20000 }
```

## 설정 (application.yml)

| 설정 키 | 기본값 | 환경 변수 |
|---------|--------|----------|
| `kiosk.admin.base-url` | `http://localhost:8080` | `KIOSK_ADMIN_BASE_URL` |
| `kiosk.admin.auth.username` | `admin` | `KIOSK_ADMIN_AUTH_USERNAME` |
| `kiosk.admin.auth.password` | `admin123` | `KIOSK_ADMIN_AUTH_PASSWORD` |
| `kiosk.payment.base-url` | `http://localhost:9090` | `KIOSK_PAYMENT_BASE_URL` |
| `kiosk.payment.secret-key` | `test_sk_dummy` | `KIOSK_PAYMENT_SECRET_KEY` |

## 외부 서비스 의존
- **관리자 서비스** (`kiosk.admin.base-url`):
  - `POST /auth/login` — 쿠키 인증
  - `GET /admin/products` — 상품 목록
  - `POST /api/sales` — 판매 확정 (Spring Retry: 3회, 200ms 간격)
- **결제 서비스** (`kiosk.payment.base-url`):
  - `POST /v1/payments` — 결제 생성
  - `POST /v1/payments/confirm` — 결제 승인

## 주요 파일
```
src/main/java/com/camping/kiosk/
  web/PaymentController.java       # /api/payments 엔드포인트
  web/ProductController.java       # /api/products 엔드포인트
  service/PaymentService.java      # 결제·판매 확정 오케스트레이션
  external/payment/PaymentClient.java   # 결제 서비스 HTTP 클라이언트
  external/admin/AdminClient.java       # 관리자 서비스 HTTP 클라이언트
  external/admin/AdminAuthClient.java   # 관리자 로그인·쿠키 캐시
src/main/resources/templates/index.html  # 키오스크 UI
```
