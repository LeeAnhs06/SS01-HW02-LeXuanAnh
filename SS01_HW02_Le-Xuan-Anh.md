Nội dung Prompt sau khi tối ưu

Hãy giải thích ngắn gọn logic nghiệp vụ của hàm Java dưới đây. Mô tả rõ điều kiện rẽ nhánh if, giá trị trả về trong từng trường hợp và cho ví dụ đầu vào - đầu ra để tôi dễ hiểu.


Phản hồi nhận được từ AI sau khi chạy prompt
Hàm checkLevel(int points) dùng để xác định hạng thành viên dựa trên số điểm tích lũy của khách hàng.


Nếu points >= 1000 → hàm trả về "VIP".


Nếu points < 1000 → hàm trả về "Standard".


Ý nghĩa nghiệp vụ:


Khách hàng đạt từ 1000 điểm trở lên được xếp hạng VIP.


Khách hàng dưới 1000 điểm được xếp hạng Standard.


Ví dụ:


checkLevel(1200) → "VIP"


checkLevel(1000) → "VIP"


checkLevel(800) → "Standard"


Như vậy, hàm chỉ có một điều kiện kiểm tra điểm tích lũy để phân loại khách hàng thành hai hạng: VIP hoặc Standard.