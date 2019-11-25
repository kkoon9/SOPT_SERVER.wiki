# 블로그 만들기(/blog)

# Request

## URL
[POST] ~/blog

## Header
| `메소드` | `파라미터` | `설명` |
|:---|:---:|:---:|
| Content-Type | x-www-form-urlencoded |  |

## Body
| `변수` | `타입` | `설명` |
|:---|:---:|:---:|
| host | string | 블로그 주인 이름 // not null |
| address | string | 블로그 url // not null |
| comment | string | 블로그 간단 소개 |
| phone | string | 블로그 주인 핸드폰 번호 |

```js
{
	    "host": "이름", // not null
            "address": "www.sopt.ss", // not null
            "comment": "반갑습니다",
            "phone": "010-1234-5678"
}
```

# Response
## Body
<b>SUCCESS </b>
```js
{
    "status": 200,
    "message": "블로그 제작 성공",
    "data": 2, // data는 hostId
    "success": true
}
```
<b>FAIL : BODY값 오류</b>
```js
{
    "status": 400,
    "message": "필요한 값이 없습니다",
    "success": false
}
```
<b> FAIL : 서버내부오류 </b>
```js
{
    "status": 500,
    "success": false,
    "message": "서버 오류"
}
```
<b> FAIL : 블로그 주인 이름 중복 오류 </b>
```js
{
    "status": 400,
    "message": "존재하는 HOST 이름입니다.",
    "success": false
}
```
<b> FAIL : 블로그 url 중복 오류 </b>
```js
{
    "status": 400,
    "message": "존재하는 url입니다.",
    "success": false
}
```