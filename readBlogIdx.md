# 호스트로 블로그 읽어오기(/blog/blogIdx)

# Request

## URL
[GET] ~/blog/blogIdx

## Header
| `메소드` | `파라미터` | `설명` |
|:---|:---:|:---:|
| Content-Type | x-www-form-urlencoded |  |

## Body
| `변수` | `타입` | `설명` |
|:---|:---:|:---:|
| blogIdx | INT | 블로그 Index(key 값) |


```js
{
    "blogIdx" : "2"
}
```

# Response
## Body
<b>SUCCESS </b>
```js
{
    "status": 200,
    "message": "블로그 index로 블로그 조회 성공",
    "data": [
        {
            "blogIdx": 2,
            "host": "남궁권",
            "address": "www.kwon.kwon",
            "comment": "반갑습니다",
            "phone": "010-1234-1234"
        }
    ],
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
<b> FAIL : 보여줄 CONTENT가 없을 때 </b>
```js
{
    "status": 204,
    "message": "블로그가 비어있습니다",
    "success": false
}
```
