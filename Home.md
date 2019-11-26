### SOPT 세미나 과제

# BASE URL
## http://13.125.42.117:3000

# 업데이트 내역
## 2019.11.26
### ~/:blogIdx/article : blogIdx(parameters)를 가져오는 방법 추가했습니다.  
- router를 선언할 때 다음과 같이 mergeParams 옵션을 true로 선언해주어야 합니다.
```js
const router = express.Router({mergeParams: true});

```
## 2019.11.24
- 회원가입에서 ID 중복체크를 분리시켰습니다.

# User
### [회원가입](https://github.com/kkoon9/SOPT_SERVER/wiki/Signup)
### [로그인](https://github.com/kkoon9/SOPT_SERVER/wiki/Signin)
### [ID 중복체크](https://github.com/kkoon9/SOPT_SERVER/wiki/Check)

# Blog
### [블로그 생성하기](https://github.com/kkoon9/SOPT_SERVER/wiki/createBlog)
### [호스트로 블로그 읽어오기](https://github.com/kkoon9/SOPT_SERVER/wiki/readBlogHost)
### [블로그 index로 블로그 읽어오기](https://github.com/kkoon9/SOPT_SERVER/wiki/readBlogIdx)
### [url로 블로그 읽어오기](https://github.com/kkoon9/SOPT_SERVER/wiki/readBlogurl)
### [전체 블로그 읽어오기](https://github.com/kkoon9/SOPT_SERVER/wiki/readAllBlog)
### [블로그 수정하기](https://github.com/kkoon9/SOPT_SERVER/wiki/updateBlog)
### [블로그 삭제하기](https://github.com/kkoon9/SOPT_SERVER/wiki/deleteBlog)

# Article
### [기사 생성하기](https://github.com/kkoon9/SOPT_SERVER/wiki/createArticle)
### [블로그 index로 기사 읽어오기](https://github.com/kkoon9/SOPT_SERVER/wiki/readArticleBlogIdx)
### [기사 index로 기사 읽어오기](https://github.com/kkoon9/SOPT_SERVER/wiki/readArticleIdx)
### [기사 수정하기](https://github.com/kkoon9/SOPT_SERVER/wiki/updateArticle)
### [기사 삭제하기](https://github.com/kkoon9/SOPT_SERVER/wiki/deleteArticle)

# Comment
### [댓글 달기](https://github.com/kkoon9/SOPT_SERVER/wiki/createComment)
### [기사 index로 댓글 읽어오기](https://github.com/kkoon9/SOPT_SERVER/wiki/readCommentArticleIdx)
### [댓글 index로 댓글 읽어오기](https://github.com/kkoon9/SOPT_SERVER/wiki/readCommentIdx)
### [댓글 수정하기](https://github.com/kkoon9/SOPT_SERVER/wiki/updateComment)
### [댓글 삭제하기](https://github.com/kkoon9/SOPT_SERVER/wiki/deleteComment)

# 오류 보고서
1. Failed to save 'package.json': The content of the file is newer. Please compare your version with the file contents.

2. TypeError: Router.use() requires a middleware function but got a Object