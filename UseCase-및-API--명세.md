# 공통 응답 포맷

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

# 상품

## 상품 Usecase

### 상품 목록 페이지

- 사용자가 원하는 카테고리에 해당하는 '상품 리스트 조회' 기능이 필요합니다.

### 상품 상세 페이지

- 사용자가 상품에 대한 자세한 정보를 얻기 위해 '상품 상세 정보 조회' 기능이 필요합니다.
- 사용자가 상품을 빠르게 주문하기 위해 '바로 구매하기' 기능이 필요합니다.

## 기능 명세

- 상품 등록
  - 신규 상품 정보 등록
  - 상품 정보 등록 시 등록된 카테고리 정보도 함께 등록
- 상품 정보 수정
  - 상품 상태 및 수량 정보 등을 수정
- 상품 리스트 조회
  - 카테고리에 해당하는 등록된 상품 리스트 조회
- 상품 상세 조회
  - 등록된 상품 상세 정보 조회

## 상품 등록

> request

```
POST /api/v1/products

{
  
}
```

> response
```
{
  "code": 201,
  "status": "CREATED",
  "message": "성공적으로 생성되었습니다."
}
```


## 상품 정보 조회

> Request

```
GET /api/v1/products/{productId}
```

> Response

```
```

## 


