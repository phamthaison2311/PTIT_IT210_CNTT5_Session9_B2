1. Tại sao đoạn check if (guestName == null) lại vô dụng?
    - Mặc định, annotation @CookieValue (cũng giống như @RequestParam) có thuộc tính required = true.
    - Cơ chế hoạt động: Khi một request gửi đến, Spring MVC sẽ quét các tham số ở dòng định nghĩa hàm (public String homePage(...)). 
      - Nếu nó thấy bạn khai báo @CookieValue("guest_name"), nó sẽ đi tìm cookie đó trong request của trình duyệt.
    - Quá trình chặn: Nếu không tìm thấy cookie guest_name (đối với khách mới), 
      - Spring sẽ ngay lập tức ném ra ngoại lệ MissingRequestCookieException và trả về lỗi 400 Bad Request.
Kết quả: Chương trình bị ngắt ngay tại cửa ngõ vào Controller. Do đó, luồng xử lý không bao giờ chạm được tới dòng số 3 (if (guestName == null)). 
         Đoạn code kiểm tra của bạn bị "vô hiệu hóa" hoàn toàn vì lỗi đã xảy ra từ trước đó.