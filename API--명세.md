## 공통 응답 포맷

```java
public class ApiResponse<T> {
    private StatusCode status; // HTTP 상태 코드
    private Integer code; // HTTP 상태 코드 value
    private String message; // 메시지
    private T data; // 응답 데이터
}
```
- 요청이 성공했을 때, {code=200, status="OK", message="OK"} 또는 {code = 201, status="CREATED", message="성공적으로 생성했습니다"} 등으로 반환합니다.
- 잘못된 API 요청 및 서버 에러인 경우에는 ErrorCode를 사용하여 메시지와 함께 적절한 응답을 반환합니다.
    - ex) 상품 정보를 찾을 수 있는 경우: {code=404, status="NOT_FOUND", message="상품 정보를 조회할 수 없습니다."}

## Member

### 기능 및 API 명세

- 회원가입(`GET /members/signup`)
  - 사용자 정보 등록
- 로그인(`POST /members/signin`)
  - 사용자 인증
- 로그아웃(`GET /members/logout`)
- 회원정보 조회(`GET /members/myinfo`)
  - 사용자 상세정보 조회
- 회원정보 변경(`PUT /members/{memberId}/edit`)
  - 사용자 정보 변경
- 배송지 정보 조회(`GET /members/{memberId}/addresses`)
- 배송지 등록(`POST /members/{memberId}/addresses`)
- 배송지 상세정보 조회(`GET /members/{memberId}/addresses/{addressId}`)

## Product

### 기능 및 API 명세

- 상품 등록(`POST /products`)
  - 신규 상품 정보 등록
  - 상품 정보 등록 시 등록된 카테고리 정보도 함께 등록
- 상품 정보 수정(`POST /products/{productId}`)
  - 상품 상태 및 수량 정보 등을 수정
- 상품 리스트 조회(`GET /products?categoryCode=?`)
  - 카테고리에 해당하는 등록된 상품 리스트 조회
- 상품 상세 조회(`GET /products/{productId}`)
  - 등록된 상품 상세정보 조회

## Order

- 주문 생성(`POST /orders`)
  - 주문 요청 전 요청할 데이터 생성
- 주문결제 요청(`POST /orders/{orderId}`)
  - 주문에 대한 결제 처리
- 주문 조회(`GET /orders`)
  - 최신순으로 결제완료된 주문 조회
- 주문 상세 조회(`GET /orders/{orderId}`)
  - 주문 상세정보 조회
- 주문 취소(`POST /orders/{orderId}/cancel`)
  - 결제완료된 주문 취소


