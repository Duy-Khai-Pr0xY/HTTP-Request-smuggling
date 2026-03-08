# HTTP-Request-smuggling
#### Xảy ra khi có sự bất đồng bộ trong việc diễn giải các yêu cầu
#### Content-Length (CL): Xác định kích thước của body theo số byte
#### Transfer-Encoding (TE): Thường sử dụng giá trị chunked để gửi dữ liệu theo từng phần mà không cần biết tổng kích thước trước 
#### Khi Proxy và Backend có cơ chế ưu tiên khác nhau (ví dụ: Proxy ưu tiên CL, còn Backend ưu tiên TE), kẻ tấn công có thể gửi một gói tin "lai" khiến Proxy nghĩ rằng đó là một yêu cầu, nhưng Backend lại thấy hai yêu cầu
