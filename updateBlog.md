# 블로그 수정하기(/blog)

# Request

## URL
[PUT] ~/blog

## Header
| `메소드` | `파라미터` | `설명` |
|:---|:---:|:---:|
| Content-Type | x-www-form-urlencoded |  |

## Body
| `변수` | `타입` | `설명` |
|:---|:---:|:---:|
| blogIdx | INT | 블로그 Index(key 값) |
| phone | STRING | 핸드폰 번호 |
| comment | STRING | 블로그 소개글 |


```js
{
	"blogIdx" : "2",
	"phone" : "010-1111-1111",
	"comment" : "SOPT 과제 중입니다."
}
```

# Response
## Body
<b>SUCCESS </b>
```js
{
    "status": 200,
    "message": "블로그 수정 성공",
    "success": true
}
```
<b> FAIL " BODY 값 오류 </b>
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
