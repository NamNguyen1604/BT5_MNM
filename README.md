# CHƯƠNG 1: LÝ THUYẾT CỐT LÕI VỀ CÔNG NGHỆ DOCKER VÀ ẢO HÓA
1.1. Khái niệm về công nghệ Docker
- Docker là một nền tảng mã nguồn mở giúp tự động hóa quá trình đóng gói, triển khai và quản lý ứng dụng dưới dạng các container độc lập.
Container của Docker cho phép cô lập hoàn toàn ứng dụng khỏi môi trường máy chủ bên dưới, đảm bảo tính nhất quán khi chạy trên các hệ thống khác nhau.
Khác với ảo hóa truyền thống (Virtual Machine), Docker chia sẻ chung nhân hệ điều hành (Kernel) của máy chủ vật lý, giúp tiết kiệm tối đa tài nguyên.
Nhờ cơ chế đóng gói gọn nhẹ, các container Docker có thể khởi động ngay lập tức trong vài phần trăm giây và tiêu tốn rất ít dung lượng lưu trữ
1.2. Các từ khóa cốt lõi trong tệp cấu hình docker-compose.yml
- Dưới đây là danh sách các từ khóa (keyword) quan trọng được sử dụng để mô tả các thành phần cấu trúc như dịch vụ (service), mạng nội bộ (network) và phân vùng lưu trữ (volume)]:
version
Ý nghĩa: Xác định phiên bản cú pháp của cấu hình Docker Compose được sử dụng để đảm bảo tính tương thích với Docker Engine.
Ví dụ: version: '3.8']
services
Ý nghĩa: Từ khóa bắt đầu để khai báo danh sách tất cả các container thành phần cấu tạo nên một hệ thống ứng dụng tổng thể].
Ví dụ:
YAML
services:
  k58-nginx: # Định nghĩa dịch vụ chạy Nginx Webserver]
image
Ý nghĩa: Chỉ định tên và phiên bản (tag) của Image mẫu được tải từ Docker Hub về để khởi tạo nên container].
Ví dụ: image: nginx:latest]
container_name
Ý nghĩa: Đặt một cái tên cố định và tường minh cho container, giúp người quản trị dễ dàng quản lý thông qua dòng lệnh].
Ví dụ: container_name: k58-nginx]
restart
Ý nghĩa: Thiết lập chính sách tự động khởi động lại container khi dịch vụ gặp sự cố, bị crash đột ngột hoặc khi máy chủ khởi động lại].
Ví dụ: restart: unless-stopped]
ports
Ý nghĩa: Thực hiện ánh xạ cổng kết nối từ máy chủ vật lý vào bên trong container theo cú pháp cấu hình Cổng_Máy_Chủ:Cổng_Container].
Ví dụ:
YAML
ports:
  - "8080:80" # Cho phép truy cập dịch vụ qua port 8080 của máy ảo]
volumes
Ý nghĩa: Gắn một thư mục hoặc tệp tin từ máy chủ vật lý vào bên trong container nhằm đồng bộ mã nguồn và lưu trữ dữ liệu bền vững không bị mất khi container bị xóa].
Ví dụ:
YAML
volumes:
  - ./myweb:/usr/share/nginx/html:ro # Gắn thư mục giao diện web ở chế độ chỉ đọc]
environment
Ý nghĩa: Khai báo các biến môi trường tùy chỉnh để cấu hình các thông số hệ thống, tài khoản hoặc mật khẩu chạy ngầm bên trong container.
Ví dụ:
YAML
environment:
  - MYSQL_ROOT_PASSWORD=root_password # Đặt mật khẩu quản trị tối cao cho cơ sở dữ liệu
depends_on
Ý nghĩa: Thiết lập thứ tự ưu tiên khởi chạy giữa các dịch vụ, đảm bảo dịch vụ nền tảng (như database) phải chạy trước ứng dụng phụ thuộc].
Ví dụ:
YAML
depends_on:
  - k58-nginx # Ứng dụng chỉ khởi chạy sau khi dịch vụ k58-nginx đã hoạt động ổn định]
networks
Ý nghĩa: Định nghĩa hoặc gán container vào một phân vùng mạng nội bộ ảo để hỗ trợ các container giao tiếp độc lập và bảo mật với nhau.
Ví dụ:
YAML
networks:
  - monitor-net # Tham gia kết nối vào mạng nội bộ monitor-net
1.3. Các ưu điểm vượt trội khi triển khai ứng dụng bằng Docker
- Tính nhất quán tối đối: Giải quyết triệt để lỗi xung đột môi trường nhờ việc đóng gói đầy đủ mã nguồn, thư viện và biến cấu hình vào một khối duy nhất.
Tối ưu hóa tài nguyên phần cứng: Chạy trực tiếp trên nhân hệ điều hành của máy chủ nên không tốn tài nguyên RAM, CPU để duy trì hệ điều hành khách như máy ảo độc lập.
- Tốc độ triển khai siêu tốc: Quá trình tạo mới, khởi chạy, dừng hoặc xóa bỏ một container phức tạp diễn ra gần như ngay tức thì chỉ trong vài giây.
Dễ dàng mở rộng và di trú: Hệ thống ứng dụng hoàn chỉnh có thể chuyển đổi linh hoạt sang bất kỳ máy chủ nào khác mà chỉ cần giữ nguyên file cấu hình Docker Compose.
1.4. Quy trình triển khai ứng dụng lên máy chủ thật không có kết nối Internet
- Để đưa một ứng dụng đã được phát triển và kiểm thử thành công trên máy tính cá nhân lên một máy chủ thực tế bị cô lập hoàn toàn với mạng Internet, ta thực hiện theo các bước sau]:
+ Bước 1: Đóng gói và xuất tệp Image tại máy cá nhân (Môi trường có Internet)
Kiểm tra và đảm bảo ứng dụng đã chạy và kiểm thử ổn định trên máy tính cá nhân].
Sử dụng câu lệnh docker save để đóng gói toàn bộ các Docker Image thành một tệp nén định dạng .tar.
Ví dụ lệnh: docker save -o nginx_image.tar nginx:latest và docker save -o nodered_image.tar nodered/node-red:latest
+ Bước 2: Sao chép tài liệu sang thiết bị lưu trữ ngoại vi
Copy toàn bộ các tệp nén .tar vừa được xuất ra từ bước 1 vào USB, ổ cứng di động hoặc đĩa DVD.
Đồng thời copy tệp cấu hình docker-compose.yml, tệp nginx.conf cùng toàn bộ mã nguồn ứng dụng (HTML/JS/Python) đi kèm].
+ Bước 3: Vận chuyển và nạp Image vào hệ thống tại máy chủ vật lý (Môi trường Offline)
Kết nối trực tiếp thiết bị lưu trữ ngoại vi (USB/Ổ cứng) vào cổng vật lý của máy chủ thật].
Di chuyển toàn bộ dữ liệu mã nguồn và cấu hình vào thư mục làm việc trên máy chủ.
Sử dụng câu lệnh docker load để giải nén và nạp ngược các tệp hình ảnh ứng dụng vào trình quản lý Docker của máy chủ.
Ví dụ lệnh: docker load -i nginx_image.tar và docker load -i nodered_image.tar
+ Bước 4: Khởi chạy và vận hành hệ thống ứng dụng
Di chuyển terminal làm việc vào đúng thư mục chứa tệp cấu hình docker-compose.yml trên máy chủ].
Thực thi câu lệnh docker compose up -d để khởi tạo lại toàn bộ hệ thống dịch vụ chạy ngầm trong môi trường offline một cách hoàn chỉnh].
# PHẦN 2: THỰC HÀNH ÁP DỤNG (APP MONITOR + ALERT DATA REALTIME)
Hệ thống của ông gồm nhiều service phối hợp chặt chẽ]. Dưới đây là kiến trúc và file cấu hình hoàn chỉnh.
1. Kiến trúc luồng dữ liệu (Data Workflow)
BƯỚC 1: KHỞI TẠO THƯ MỤC DỰ ÁN MỚI TRÊN UBUNTU
<img width="463" height="89" alt="image" src="https://github.com/user-attachments/assets/3be2dc3d-c004-4e3e-93e1-0a7219578df5" />

BƯỚC 2: TẠO FILE DOCKER-COMPOSE.YML TỔNG HỢP (6 DỊCH VỤ)
Hệ thống của mình yêu cầu chạy đồng thời 6 thành phần để giám sát dữ liệu realtime bao gồm: MariaDB (lưu giá trị tức thời), InfluxDB (lưu lịch sử), Grafana (vẽ biểu đồ), Node-RED (lấy dữ liệu + alert), Flask API (bốc dữ liệu cho frontend) và Nginx (làm webserver hiển thị).
- Tạo file cấu hình cốt lõi:
  <img width="353" height="34" alt="image" src="https://github.com/user-attachments/assets/6536c75c-3ded-48b1-8342-56820e1fac55" />

BƯỚC 3: PHÂN QUYỀN THƯ MỤC NODERED
<img width="468" height="56" alt="image" src="https://github.com/user-attachments/assets/87ec0a4c-8064-403b-b619-550872bba1dd" />

BƯỚC 4: KHỞI CHẠY KHỞI ĐỘNG CỤM HỆ THỐNG
<img width="457" height="371" alt="image" src="https://github.com/user-attachments/assets/c6d35080-317a-4766-aa46-7ca525ba2d8e" />
BƯỚC 5: KHỞI TẠO BẢNG LƯU TRỮ TRONG MARIADB ĐỂ GHI DỮ LIỆU TỨC THỜI
<img width="478" height="328" alt="image" src="https://github.com/user-attachments/assets/8bcbb150-765d-4310-9afc-83d0e547bdbf" />
BƯỚC 6: SƠ ĐỒ MẠCH ĐIỀU PHỐI NODE-RED CHUẨN HÓA
<img width="469" height="185" alt="image" src="https://github.com/user-attachments/assets/492c74b2-9f66-485c-b71a-6eb36159bdd8" />
- Mạch Node-RED hoàn chỉnh thực hiện lấy dữ liệu động từ API, tự động tách số, chia thành 3 luồng riêng biệt để nuôi MariaDB (qua biến msg.topic), nuôi InfluxDB (qua biến msg.payload) và lọc điều kiện cảnh báo gửi Telegram:
TẠO BẢNG TRONG MARIADB ĐỂ LƯU GIÁ VÀNG
<img width="475" height="340" alt="image" src="https://github.com/user-attachments/assets/3bac8ad8-6971-4e17-a528-fdb368b39c06" />
BẬT NỐT CÁC CONTAINER CÒN LẠI (INFLUXDB, GRAFANA, NODERED)
Mở Node red
<img width="959" height="535" alt="image" src="https://github.com/user-attachments/assets/4cd37d5e-ddb7-44ed-bbea-901629266ece" />

<img width="565" height="530" alt="image" src="https://github.com/user-attachments/assets/0c760f94-7c67-46f7-b9bb-d449d3227ad9" />
<img width="563" height="539" alt="image" src="https://github.com/user-attachments/assets/59c6dea2-a6a5-4189-953d-c1a404f72253" />
- Kết quả sau khi triển khai:
<img width="959" height="506" alt="image" src="https://github.com/user-attachments/assets/ed3ff5b5-1ae9-40dd-8a73-b624758e1ee5" />
<img width="461" height="185" alt="image" src="https://github.com/user-attachments/assets/5dd2c74e-1d6b-48b8-8b48-b76c6e72085b" />

BƯỚC 8: GIAO DIỆN WEB FRONTEND TỔNG HỢP QUA WEBSERVER NGINX
1. File giao diện Frontend Nginx
- <img width="952" height="982" alt="image" src="https://github.com/user-attachments/assets/47eb3894-fc4b-4d86-88da-e211d17dec5f" />
2. File cấu hình điều hướng Nginx
- <img width="472" height="471" alt="image" src="https://github.com/user-attachments/assets/8d1371f7-9206-48ae-be21-92a7d4cb683e" />
<img width="956" height="509" alt="image" src="https://github.com/user-attachments/assets/d26fcd0f-ece0-436c-87ab-d4d3fb756cd7" />
BƯỚC 9: QUY TRÌNH ĐÓNG GÓI, XÓA VÀ KHÔI PHỤC CONTAINER OFFLINE
1. Xuất container Flask API ra file nén .tar
<img width="937" height="229" alt="image" src="https://github.com/user-attachments/assets/9e5c155e-aa35-4d7a-841f-6d17cef91fab" />
2.Xóa sạch container đang chạy khỏi hệ thống:
<img width="473" height="443" alt="image" src="https://github.com/user-attachments/assets/dbe02b47-a383-4325-8502-dca3acb07402" />
3. Load lại container từ file nén để khôi phục hạ tầng gốc:
 <img width="463" height="352" alt="image" src="https://github.com/user-attachments/assets/5148e24e-4906-4d92-abdd-7b7202e5cc49" />




