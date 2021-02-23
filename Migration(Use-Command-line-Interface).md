#### 1.DbContext를 상속받는 Class 파일 생성

DATA 폴더 생성 -> ~Context.cs 파일 생성

_/Data/MyAppContext.cs_

```cs
using Microsoft.EntityFrameworkCore;
using MyApp.Models;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;

namespace MyApp.Data
{
    public class MyAppContext : DbContext
    {
        public MyAppContext(DbContextOptions options) : base(options) { }

        //DataBase Table로 매핑
        public DbSet<Student> Students { get; set; }
        public DbSet<Teacher> Teachers { get; set; }

    }
}
```
#### 2.Command-line Tool 실행

프로젝트 우클릭 > Open Command Line > Developer Command Prompt

if 해당경로에 메뉴가 안보이는 경우

-> https://marketplace.visualstudio.com/items?itemName=MadsKristensen.OpenCommandLine 에서 Visual Studio 확장프로그램 설치

<img src="https://user-images.githubusercontent.com/25132148/108684073-bd06fb80-7535-11eb-9653-b25bae0aa946.png" width="55%" height="55%">


#### 3.Command Prompt 실행

dotnet ef 명령어 입력 -> Command-line Tool 정상 설치 여부 확인

<img src="https://user-images.githubusercontent.com/25132148/108685295-54b91980-7537-11eb-8403-0cb5e04e4a67.png" width="80%" height="80%">


#### 4.dotnet ef migrations add +Migration명 입력 :Migration Code 생성

<img src="https://user-images.githubusercontent.com/25132148/108788937-71e3fb80-75bc-11eb-97fc-66ed28b5f08b.png" width="80%" height="80%">

*****
실행 완료 후 Migrations 폴더 생성됨

 - ~ContextModelSnapShot.cs: dotnet ef migrations add ~ 최초 실행 시 한번만 생성되며, 추후 해당 명령어 실행 시마다 업데이트 되는 파일

<img src="https://user-images.githubusercontent.com/25132148/108789029-b40d3d00-75bc-11eb-8e86-dd9b0bbe7362.png" width="40%" height="40%">

#### 5.dotnet ef database update :생성된 Migration Code를 사용하여 DB Table 생성

<img src="https://user-images.githubusercontent.com/25132148/108789832-8b864280-75be-11eb-96be-c660df7e61db.png" width="80%" height="80%">

<img src="https://user-images.githubusercontent.com/25132148/108790277-a1483780-75bf-11eb-8c5b-9863c8ca5c38.png" width="45%" height="45%">







