# App Student Management
### Quản lý thông tin khách hàng

+customer
+Subject
+Mark
# The 4th sprint task:
# User story 8: Model Database
### Database: nơi lưu trữ dữ liệu

Model: là lớp (class) trong Laravel dùng để đại diện cho một bảng trong database và tương tác với bảng đó thông qua các phương thức của Eloquent.
```class custom extends Model

{
    public $fillable = [
        'customID',
        'customName',
        'customAddress',
    ];
}


```
Table: Student(id, studentID, studentName, studentAddress, CreatedAt)

# User story 9: ORM
ORM là kĩ thuật làm việc với cơ sở dữ liệu bằng đối tượng
# code 
```
php artisan key:generate
php artisan migrate
php artisan db:seed
```
Student Model Class Student extends Model {
}
```
php artisan key:generate
```

# User story 10: CRUD
Là 4 thao tác cơ bản khi làm việc với dữ liệu (Create-Read-Update-Delete)