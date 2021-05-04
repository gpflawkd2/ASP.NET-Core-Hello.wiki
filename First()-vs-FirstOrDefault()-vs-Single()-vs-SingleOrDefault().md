1) First() : 조회된 데이터가 없을 때 오류 발생
2) FirstOrDefault() : 조회된 데이터가 없을 때 결과값으로 null을 return
3) Single() : 조회된 데이터가 없거나 2개 이상일 때 오류 발생
4) SingleOrDefault() : 조회된 데이터가 2개 이상일 때 오류 발생

```cs
// example
var _user = db.Users.SingleOrDefault(u => u.UserNo == 2);
```
