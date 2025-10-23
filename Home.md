# User story 1 
- As a beginner PHP learner I want to know that a PHP script always starts with So that I can write valid PHP code that runs correctly.

- Acceptance Criteria:

- PHP code must begin with <?php tag.

- PHP code must end with ?> tag (nếu cần, với file PHP thuần có thể bỏ ?>).

- Code runs without syntax error in PHP interpreter.  
code :
```$quoc = "quoc";
        echo $quoc . "<br>";

        $age = ;
        if ($age > 18) {    
            echo "Du tuoi bau cu<br>";
        } else {
            echo "Khong du tuoi<br>";
        }

        $a = 4;
        $b = 9;
        $sum = $a + $b;
        echo "sum = $sum<br>";
```

# User story 2: Php Programming Control
- Cấu trúc điều kiện: if, else, elseif, switch — dùng để rẽ nhánh chương trình theo điều kiện.

- Vòng lặp: for, while, do...while, foreach — lặp lại một khối mã nhiều lần.

- Câu lệnh điều khiển luồng: break, continue, return, exit — dùng để dừng, bỏ qua hoặc thoát khỏi hàm/chương trình.  
code:
```<?php
$age = 20;
if ($age >= 18) {
    echo "Bạn đã đủ tuổi trưởng thành.";
} else {
    echo "Bạn chưa đủ tuổi.";
}
echo "<br>Số từ 1 đến 5: ";
for ($i = 1; $i <= 5; $i++) {
    echo $i . " ";
}
$colors = ["Đỏ", "Xanh", "Vàng"];
echo "<br>Màu sắc: ";
foreach ($colors as $color) {
    echo $color . " ";
}
?> 
```

# User story 3: Method
- Method trong PHP là một hàm được định nghĩa bên trong class.

- Nó dùng để mô tả hành vi hoặc chức năng của đối tượng.

- Khi tạo một object, ta có thể gọi method đó để thực hiện hành động cụ thể.  
code:
```
<?php
class Calculator {
    // Method cộng
    public function add($a, $b) {
        return $a + $b;
    }

    // Method trừ
    public function subtract($a, $b) {
        return $a - $b;
    }
}

$calc = new Calculator();
echo "5 + 3 = " . $calc->add(5, 3);
echo "<br>5 - 3 = " . $calc->subtract(5, 3);
?>
```

# User story 4: Php In Web evolopment
- PHP là ngôn ngữ lập trình phổ biến dùng để phát triển web.
- Nó chạy trên server và tạo ra các trang web động.
- PHP dễ học, linh hoạt và tương thích với nhiều cơ sở dữ liệu như MySQL.
- Ngôn ngữ này được dùng để xây dựng website, blog, và hệ thống quản lý nội dung.
- Nhiều nền tảng nổi tiếng như WordPress được viết bằng PHP.

# user story 5 : Route
- Route là đường dẫn xác định cách ứng dụng web xử lý yêu cầu từ người dùng.
- Nó kết nối URL với hàm hoặc controller tương ứng.
- Nhờ route, ứng dụng biết phải hiển thị nội dung hoặc hành động nào khi truy cập một địa chỉ cụ thể.  
code:
```
use App\Http\Controllers\Auth\AuthenticatedSessionController;
use App\Http\Controllers\Auth\ConfirmablePasswordController;
use App\Http\Controllers\Auth\EmailVerificationNotificationController;
use App\Http\Controllers\Auth\EmailVerificationPromptController;
use App\Http\Controllers\Auth\NewPasswordController;
use App\Http\Controllers\Auth\PasswordController;
use App\Http\Controllers\Auth\PasswordResetLinkController;
use App\Http\Controllers\Auth\RegisteredUserController;
use App\Http\Controllers\Auth\VerifyEmailController;
use Illuminate\Support\Facades\Route;

Route::middleware('guest')->group(function () {
    Route::get('register', [RegisteredUserController::class, 'create'])
        ->name('register');

    Route::post('register', [RegisteredUserController::class, 'store']);

    Route::get('login', [AuthenticatedSessionController::class, 'create'])
        ->name('login');

    Route::post('login', [AuthenticatedSessionController::class, 'store']);

    Route::get('forgot-password', [PasswordResetLinkController::class, 'create'])
        ->name('password.request');

    Route::post('forgot-password', [PasswordResetLinkController::class, 'store'])
        ->name('password.email');

    Route::get('reset-password/{token}', [NewPasswordController::class, 'create'])
        ->name('password.reset');

    Route::post('reset-password', [NewPasswordController::class, 'store'])
        ->name('password.store');
});

Route::middleware('auth')->group(function () {
    Route::get('verify-email', EmailVerificationPromptController::class)
        ->name('verification.notice');

    Route::get('verify-email/{id}/{hash}', VerifyEmailController::class)
        ->middleware(['signed', 'throttle:6,1'])
        ->name('verification.verify');

    Route::post('email/verification-notification', [EmailVerificationNotificationController::class, 'store'])
        ->middleware('throttle:6,1')
        ->name('verification.send');

    Route::get('confirm-password', [ConfirmablePasswordController::class, 'show'])
        ->name('password.confirm');

    Route::post('confirm-password', [ConfirmablePasswordController::class, 'store']);

    Route::put('password', [PasswordController::class, 'update'])->name('password.update');

    Route::post('logout', [AuthenticatedSessionController::class, 'destroy'])
        ->name('logout');
});

```

# User story 6: Controller
## nội dung:
- Controller là thành phần trung gian giữa Model và View trong mô hình MVC.
- Nó xử lý yêu cầu từ người dùng, gọi dữ liệu cần thiết rồi trả kết quả về giao diện.  
code:
```
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class SinhvienController extends Controller
{
    public function hienthiSinhvien(){

        return(view('', compact('')));
    }
}
``

# User story : View
- View là phần giao diện hiển thị cho người dùng.
- Trong Laravel, Views thường nằm trong thư mục resources/views.