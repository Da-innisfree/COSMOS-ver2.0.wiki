# 회원
## 가입
```http
POST /signup
```
* Request
```json
{
  "user_id":
  "user_pw":
  "user_name":
  "user_phone":
}
```
* Response
```
 true or false
```
## 아이디 찾기

## 비밀번호 변경

## 로그인
```http
POST /user/login
```
* Request
```json
{
  "user_id":
  "user_pw":
}
```
* Response
```json
{
  "token" : 
  "userId" : 
}
```
## 회원 정보
```http
GET /user/{user_id}
```
* Response
```json
{
  "email" :
  "name" :
  "phone" :
}
```
## 아이디 중복 확인
```http
POST /user/check/id
```
* Request
```json
  "user_id":
```
* Response
```
 true or false
```
## 로그아웃

## 주소추가
```http
POST /user/address
```

## 주소조회
```http
GET /user/address/{id}
```

# 상품
## 상품리스트

```http
GET /{gender}/{category}
```
* Response
```json
[
  {
    "product_id" :
    "product_name" :
    "product_price" :
    "product_color" : [중복 제거],
    "사진" :
    "사진" :
  }
  ...
]
```
## 상품상세
```http
GET /product/{product_id}
```
* Response

```json
{
  "product_poto" : [ ],
  "product_name" :
  "product_price" :
  "product_detail" : [
    product_color :
    ..
  ],
  "product_content" :
  "product_info" :
}
```

## 추천상품

## 상품등록

# 장바구니
```http
GET /cart/{user_id}
```
* Response

```json
[
  {
    "product_poto" : [ ],
    "product_name" :
?????
  }
  ...
]
```
# 주문