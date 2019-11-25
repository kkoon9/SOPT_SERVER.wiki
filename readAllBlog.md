# 전체 블로그 읽어오기(/blog)

# Request

## URL
[GET] ~/blog

## Header
| `메소드` | `파라미터` | `설명` |
|:---|:---:|:---:|
| Content-Type | x-www-form-urlencoded |  |

## Body
| `변수` | `타입` | `설명` |
|:---|:---:|:---:|
|  |  |  |


```js

```

# Response
## Body
<b>SUCCESS </b>
```js
{
    "status": 200,
    "message": "블로그 전체 조회 성공",
    "data": [
        {
            "blogIdx": 1,
            "host": "최진민",
            "address": "www.sopt.ss",
            "comment": "반갑습니다",
            "phone": "010-1234-5678"
        },
        {
            "blogIdx": 2,
            "host": "남궁권",
            "address": "www.kwon.kwon",
            "comment": "반갑습니다",
            "phone": "010-1234-1234"
        },
        {
            "blogIdx": 3,
            "host": "최영훈",
            "address": "www.young.hoon",
            "comment": "반갑습니다",
            "phone": "010-5678-1234"
        }
    ],
    "success": true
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
