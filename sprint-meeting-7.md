# user story 14: Restful API(get)
### 1. miêu tả   
-RESTful API (GET) là HTTP GET phương pháp lấy dữ liệu Định dạng JSON hoặc XML . Các yêu cầu GET thường được lưu vào bộ nhớ đệm để cải thiện hiệu suất và có thể dễ dàng kiểm tra bằng trình duyệt hoặc các công cụ như Postman.
### 
```
public function bookStore(Request $request)
    {
        
        $book = Book::all();
        $data = json_decode($book, true);
        return response()->json($data);
    } 
```  
- demo ( ảnh )  

# user story 15: Resful API(post)
1. miêu tả  
2. code 
3. demo
