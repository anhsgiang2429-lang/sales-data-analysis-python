# Phân tích dữ liệu bán hàng bằng Python

Dự án cá nhân thuộc học phần **5.5 – Phân tích dữ liệu cơ bản với NumPy, Pandas và Matplotlib**.

**Sinh viên:** Bùi Phạm Anh Giang  
**Lớp:** T26CQHT01-B  
**Trường:** Học viện Công nghệ Bưu chính Viễn thông  
**Giảng viên hướng dẫn:** Thầy Nguyễn Quang Huy

## 1. Giới thiệu

Dự án xây dựng quy trình phân tích dữ liệu bán hàng bằng Python: đọc CSV, kiểm tra và làm sạch dữ liệu, thống kê tổng quan, phân tích theo nhiều chiều và trực quan hóa bằng Matplotlib. Bộ dữ liệu mới gồm **10.000 đơn hàng** từ tháng 01 đến tháng 06/2026, phục vụ mục đích học tập, không phải doanh số thực tế của doanh nghiệp.

## 2. Công nghệ và mục tiêu

- **Pandas:** đọc, làm sạch, nhóm và tổng hợp dữ liệu.
- **NumPy:** tính toán doanh thu trung bình.
- **Matplotlib:** tạo 5 biểu đồ PNG.
- **Python / VS Code:** lập trình, chạy và kiểm chứng kết quả.

Chương trình phân tích doanh thu và số lượng theo tháng, sản phẩm, danh mục, khu vực và nhân viên.

## 3. Cấu trúc repository

```text
sales-data-analysis-python/
├── sales_analysis.py
├── sales_data.csv
├── README.md
└── images/
    ├── doanh_thu_theo_thang.svg
    ├── top_san_pham_doanh_thu.svg
    ├── doanh_thu_theo_danh_muc.svg
    └── ...
```

Khi chạy `sales_analysis.py`, chương trình tạo hoặc ghi đè **5 biểu đồ PNG** trong thư mục `images/`. Các file SVG hiện có trên GitHub là ảnh minh họa lưu từ trước, **không được tạo hoặc cập nhật bởi mã Python hiện tại**.

## 4. Hướng dẫn chạy

Cài đặt thư viện:

```bash
pip install numpy pandas matplotlib
```

Chạy chương trình tại thư mục gốc của repository:

```bash
python sales_analysis.py
```

Chương trình đọc `sales_data.csv`, bỏ dòng thiếu/trùng, in kết quả tổng hợp và lưu 5 biểu đồ PNG vào `images/`. Cột ngày bán được chuyển sang dữ liệu thời gian; đường dẫn file dựa trên vị trí tệp Python nên có thể chạy từ các thư mục terminal khác nhau.

## 5. Kết quả tổng quan sau khi xử lý

| Chỉ số | Kết quả |
|---|---:|
| Số đơn hàng | **10.000** |
| Tổng số lượng | **23.796 sản phẩm** |
| Tổng doanh thu | **63.898.985.000 VNĐ** |
| Doanh thu trung bình/đơn | **6.389.898,5 VNĐ** |
| Khoảng thời gian | **01–06/2026** |
| Tháng doanh thu cao nhất | **01/2026 – 12.914.727.000 VNĐ** |
| Sản phẩm doanh thu cao nhất | **MacBook – 4.292.626.000 VNĐ** |
| Danh mục doanh thu cao nhất | **Điện tử – 32.361.365.000 VNĐ** |
| Khu vực doanh thu cao nhất | **Miền Nam – 23.331.581.000 VNĐ** |
| Nhân viên doanh thu cao nhất | **Dũng – 5.676.271.000 VNĐ** |

Số liệu được tính trực tiếp từ file CSV mới (10.000 bản ghi hợp lệ, không có bản ghi thiếu hoặc trùng hoàn toàn; 10.000 mã đơn hàng riêng biệt).

## 6. Trực quan hóa kết quả

### 6.1. Doanh thu theo tháng
![Doanh thu theo tháng](images/doanh_thu_theo_thang.svg)

### 6.2. Top 6 sản phẩm theo doanh thu
![Top sản phẩm theo doanh thu](images/top_san_pham_doanh_thu.svg)

### 6.3. Doanh thu theo danh mục
![Doanh thu theo danh mục](images/doanh_thu_theo_danh_muc.svg)

### 6.4. Doanh thu theo khu vực
![Doanh thu theo khu vực](images/doanh_thu_theo_khu_vuc.svg)

### 6.5. Doanh thu theo nhân viên
![Doanh thu theo nhân viên](images/doanh_thu_theo_nhan_vien.svg)

## 7. Một số nhận xét

- Doanh thu tháng 01 cao nhất, trong khi tháng 03 thấp nhất (9.470.218.000 VNĐ).
- Doanh thu danh mục Điện tử chiếm khoảng **50,64%** toàn bộ doanh thu.
- Miền Nam có doanh thu cao nhất; Hà Nội đứng thứ hai (21.839.173.000 VNĐ).
- Dũng đứng đầu nhóm nhân viên về doanh thu. Đây chỉ là tổng doanh thu ghi nhận theo nhân viên, chưa phải đánh giá hiệu suất sau khi điều chỉnh theo số ca hoặc số khách được phân bổ.

## 8. Video demo

**[Xem video demo trên YouTube](https://www.youtube.com/watch?v=7p1GEF54Ic8)**

Video được cung cấp làm tài nguyên tham khảo về quá trình triển khai dự án. **Lưu ý:** dữ liệu hiện đã được mở rộng lên 10.000 đơn hàng; nếu video quay từ phiên bản cũ thì các chỉ số trong video có thể khác bộ dữ liệu hiện hành.

## 9. Khả năng tái lập và hạn chế

Có thể tái lập các bảng thống kê và biểu đồ bằng cách chạy mã nguồn với CSV hiện có. Bộ dữ liệu phục vụ mục đích học tập, chỉ bao phủ 6 tháng, chưa có giá vốn, lợi nhuận hoặc đặc điểm khách hàng. Hướng phát triển bao gồm dữ liệu thời gian dài hơn, dashboard tương tác, dữ liệu chi phí và mô hình dự báo khi có dữ liệu lịch sử phù hợp.

---
**Ghi chú:** Các con số là kết quả từ bộ dữ liệu mô phỏng trong repository, không đại diện cho hoạt động bán hàng ngoài thực tế.
