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
### code 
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
Định nghĩa CRUD là viết tắt của bốn thao tác cơ bản khi làm việc với cơ sở dữ liệu hoặc một hệ thống lưu trữ dữ liệu:
C – Create: Tạo mới (ví dụ: thêm bản ghi vào bảng, thêm người dùng mới).

R – Read: Đọc, truy vấn dữ liệu (ví dụ: lấy danh sách sinh viên từ bảng).

U – Update: Cập nhật, chỉnh sửa dữ liệu đã có (ví dụ: đổi tên sinh viên có id = 05 từ "Nam" thành "Minh").

D – Delete: Xóa dữ liệu (ví dụ: xóa sinh viên có ID = 5).
```
class CustomerController extends Controller
{
    public function readCustomer()
    {
        $customer = Customer::All();
        return view('Customer', compact('customer'));
    }
}
```
### custom blade.php
```@foreach($customer as $st)

<div class ="row">
<div class ="col"> {{$st -> customerName}}</div>
<div class ="col"> {{$st -> customerAddress}}</div>

</div>

@endforeach
</div>
```
# user story 11: review
