#### 1. ~Repository.cs 파일 생성
  
_StudentRepository.cs_

```cs
using MyApp.Models;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;

namespace MyApp.Data.Repositories
{
    public class StudentRepository : IStudentRepository
    {
        private readonly MyAppContext _context;

        public StudentRepository(MyAppContext context)
        {
            _context = context;
        }

        public void AddStudent(Student student)
        {
            /*
            DB 변동없음
            EntityFramework에서 메모리 내에 Student Entity가 DB에 추가될 준비가 되었다는 변동사항만 추적하고 있음
            */
            _context.Students.Add(student);
        }

        public void Save()
        {
            //변동사항들을 DB에 저장
            _context.SaveChanges();
        }

        public IEnumerable<Student> GetAllStudent()
        {
            var result = _context.Students.ToList();
            return result;
        }

        public Student GetStudent(int id)
        {
            var result = _context.Students.Find(id);
            return result;
        }
    }
}
```

#### 2. Extract Interface -> Interface(I+Repository명.cs) 파일 생성

<img src="https://user-images.githubusercontent.com/25132148/106827930-ad318f80-66cc-11eb-9bd4-5680cf3b2444.png" width="50%" height="50%">
   
<img src="https://user-images.githubusercontent.com/25132148/106828212-16190780-66cd-11eb-9f00-418a8300ac6c.png" width="70%" height="60%">

*****  

_IStudentRepository.cs_

```cs
using System.Collections.Generic;
using MyApp.Models;

namespace MyApp.Data.Repositories
{
    public interface IStudentRepository
    {
        void AddStudent(Student student);
        IEnumerable<Student> GetAllStudent();
        Student GetStudent(int id);
        void Save();
    }
}
```

#### 3. Startup.cs 파일에 Interface Service 연동

```cs
public class Startup
    {
        private readonly IConfiguration _config;

        //ctor + Tab 2번 -> 생성자 생성
        //IConfiguration 서비스를 통해 appsettings.json 파일을 불러올 수 있음
        public Startup(IConfiguration config)
        {
            _config = config;
        }
        // IServiceCollection: 컨테이너
        // 컨테이너에 services 를 추가함(의존성 주입:Defendency Injection)
        // 어플리케이션 어느곳에서든지 이 서비스를 간편한 방법으로 사용할 수 있음
        public void ConfigureServices(IServiceCollection services)
        {
            services.AddDbContext<MyAppContext>(options =>
            {
                //GetConnectionString: MyAppConnection의 Value값을 불러옴
                options.UseSqlServer(_config.GetConnectionString("MyAppConnection"));
            });

            /*
            Scoped() 함수는 첫 번째 파라미터(ITeacherRepository)를 필요로 하는 곳에서 http 요청이 있을 때마다
            instance를 생성하고 생성된 instance를 http 요청 안에서 계속 재사용하는 생명주기를 가지고 있음
            데이터 접근 컴포넌트에서 많이 쓰임
            */

            //첫 번째 파라미터(ITeacherRepository)는 앞으로 서비스로서 Application 안에서 쓸 수 있게 하고 TeacherRepository는 ITeacherRepository에 구현화된 클래스로서 사용하라는 의미
            services.AddScoped<ITeacherRepository, TeacherRepository>();
            services.AddScoped<IStudentRepository, StudentRepository>();

            //Mvc 실행
            services.AddMvc();
        }
```

#### 4. ~Controller.cs 에서 함수 호출

_HomeController.cs_

```cs
        [HttpPost]
        //사이트간 요청 위조 예방 > html페이지 Form의 Token 체크(recommend!!)
        [ValidateAntiForgeryToken]
        public IActionResult Student(StudentTeacherViewModel model)
        //받고 싶은 데이터만 받는 방법: Bind Attribute 사용
        //public IActionResult Student([Bind("Name, Age")] Student model)
        //public IActionResult Student(Student model)
        {
            //유효성 검사
            if (ModelState.IsValid)
            {
                //true 리턴시, model 데이터를 Student 테이블에 저장
               _studentRepository.AddStudent(model.Student);
               _studentRepository.Save();
            }
            else
            {
                //TagHelper를 이용한 에러내용 출력
            }
            return View();
        }
```