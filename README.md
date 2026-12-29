# Nhóm 2 - Mưa Ba Miền

## Đề tài và hai câu hỏi
1. Mùa mưa ở Hà Nội, Đà Nẵng, TP.HCM rơi vào tháng nào?
2. Lượng mưa năm thay đổi ra sao trong 10 năm?

## Nguồn dữ liệu
- **Nguồn:**  [Open-Meteo Historical Weather](https://open-meteo.com/en/docs/historical-weather-api)
- **Biến :** `precipitation_sum` (tổng lượng mưa ngày, mm)
- **Ngày tải:** 19/12/2026
- **Giấy phép:** Dữ liệu được cấp theo [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
[Weather data by Open-Meteo.com](https://open-meteo.com/)

## Cách chạy lại từ đầu

1. Cài thư viện: `pip install pandas matplotlib`
2. Chạy lần lượt trong thư mục `notebooks/`:
   - `01_lay_du_lieu.ipynb`: kiểm tra dữ liệu gốc
   - `02_lam_sach.ipynb`: làm sạch, lưu vào `data/clean/`
   - `03_phan_tich.ipynb`: phân tích, vẽ biểu đồ vào `figures/`

## Kết quả chính
1. Mùa mưa chính ở Hà Nội là tháng 5–10, TP.HCM là tháng 5–11, còn Đà Nẵng muộn hơn, vào tháng 9–12.
2. Lượng mưa trung bình năm của ba thành phố khá gần nhau, khoảng 2.200–2.300 mm.
3. Đà Nẵng có xu hướng tăng rõ nhất, TP.HCM tăng nhẹ nhưng chưa chắc chắn, Hà Nội dao động không theo xu hướng.

## Ai làm gì, có dùng AI ở đâu
-**Lê Trung Kiên - 1250571**: điều phối

-**Nguyễn Danh Huy Bách - 1249271**: kỹ sư dữ liệu

-**Nguyễn Xuân Bách -1249371**: Phân tích viên 

-**Phùng Quang Anh - 0045471**:Trực quan, kể chuyện

-**Trần Duy Linh -1517771**: Kiểm định, tài liệu

-dùng gemini tạo notebook, làm sạch dữ liệu và tạo mẫu readme.md
