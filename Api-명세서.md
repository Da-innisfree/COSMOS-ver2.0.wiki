# 회원
## 가입
```
POST /user
```
* Request
```
{
  "user_id":
  "user_pw":
  "user_name":
  "user_phone":
}
```
* Response
```

```
## 아이디 찾기

## 비밀번호 변경

## 로그인
```
POST /user/login
```
* Request
```
{
  "user_id":
  "user_pw":
}
```
* Response
```

```
## 회원 정보
```
get /user/{user_id}
```
* Response
```
{

}
```
## 아이디 중복 확인
## 로그아웃

# 상품
## 상품리스트

```
get /{gender}/{category}
```
* Response
```
[
  {
    "product_id" :
    "product_name" :
    "product_price" :
    "product_color" :
    "사진" :
    "사진" :
  }
  ...
]
```
## 상품상세
```
get /product/{product_id}
```
* Response

```
{
  "product_poto" : [ ],
  "product_name" :
  "product_price" :
  "product_detail" : [ ],
  "product_content" :
  "product_info" :
}
```

## 추천상품

## 상품등록

# 장바구니
```
get /cart/{user_id}
```
* Response

```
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