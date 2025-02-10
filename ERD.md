## 상품 ERD

<img width="914" alt="스크린샷 2025-01-29 오후 7 09 02" src="https://github.com/user-attachments/assets/afed5aa5-0f0b-4bc3-839f-6edd0c7111a2" />

https://dbdiagram.io/d/idolu-product-6799e215263d6cf9a05f909a

### 카테고리 DB 설계

카테고리 DB 설계에 있어서 parent_id 컬럼을 사용하여 부모-자식 관계를 표현하는 경우도 있습니다. 이러한 방식은 카테고리 깊이가 깊어질수록 조인이 많아질 수 있고, 이는 성능에 안좋은 영향을 미칠 수 있습니다.

<img width="1399" alt="스크린샷 2025-02-09 오후 5 39 33" src="https://github.com/user-attachments/assets/d1924504-c9f3-47d7-8d3a-ae79a4881792" />

무신사 url을 살펴보면 NEW 첫 카테고리를 선택하는 경우에는 쿼리 파라미터로 `sectionId=200`을 서버에 요청하고, 뷰티-헤어기기를 선택하는 경우 `categoryCode=104008`을 서버에 쿼리 파라미터로 보내고 있습니다. 옆에 있는 프레그런스, 선케어를 선택하는 경우에는 각각 `categoryCode=104005`, `categoryCode=104002`로 쿼리 파라미터를 보냅니다.

무신사가 선택한 카테고리 설계를 **경로 열거 타입**이라고 합니다. parent_id를 사용하는 대신 categoryCode 컬럼을 사용하여 전체 탭을 조회하는 경우에는 `LIKE '104%'`로, 하위 카테고리 탭을 조회하는 경우에는 `LIKE '104008%'`로 조회하여 인덱스를 사용한 조회가 가능하다는 장점이 있어 이를 사용한 카테고리 설계를 진행했습니다.