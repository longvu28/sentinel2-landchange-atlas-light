# Sentinel-2 LandChange Atlas Light

Bản mở rộng độc lập của [Sentinel-2 LandChange Atlas](https://github.com/longvu28/sentinel2-landchange-atlas-demo) — BTL Học máy cơ bản, Đề tài 7, Nhóm 7. Giao diện sáng, không cần máy chủ, không tải dữ liệu người dùng ra ngoài.

## Chạy website

Giải nén, mở `index.html` bằng trình duyệt hoặc phục vụ thư mục qua HTTP (`python -m http.server 8000`). Để triển khai GitHub Pages, tạo repo mới, đưa **nội dung** của thư mục này vào nhánh `main`, vào Settings → Pages → Deploy from a branch → main → /(root) → Save. Giữ nguyên đường dẫn tương đối.

## Hai quy trình sử dụng

- **Khảo sát vùng:** 8 vùng có sẵn từ nghiên cứu, ảnh T1/T2, vùng đồng thuận, so sánh 2D, biểu diễn 3D dạng phối cảnh Canvas, ghi nhận khảo sát lưu cục bộ và CSV. Chiều cao cột biểu thị số phiếu đồng thuận, không phải độ cao địa hình/công trình. Ngưỡng 3/5, 4/5, 5/5 tính trên khung 120×120; vùng phát hiện ban đầu và diện tích đạt ngưỡng trong cả khung có thể khác nhau. NoData được tách riêng.
- **Phân tích GeoTIFF:** dùng một mô hình GMM đầy đủ K=14, seed 0, scaler T1, bảng ánh xạ cụm → lớp của nhóm. Nhập T1; tùy chọn T2 cùng lưới. Mô hình tính log mật độ Gauss và gán cụm có hậu nghiệm lớn nhất, sau đó ánh xạ sang 5 lớp. Xuất nhãn mỗi pixel và biến động (nếu có T2). Đây là suy luận trực tiếp, không huấn luyện lại.

## Dữ liệu đầu vào tương thích

GeoTIFF UInt16, 12 kênh theo thứ tự `B2,B3,B4,B8,B5,B6,B7,B8A,B11,B12,n_obs,water_freq`, có metadata tên kênh GDAL. Hệ số phản xạ 10000; n_obs=0 là NoData. Lưới 10 m, EPSG:32648, interleave pixel, strip/tile, không nén hoặc LZW, predictor 1/2. Classic TIFF hoặc BigTIFF. Giới hạn 250.000 pixel và 30 MB mỗi file để demo nhanh; cắt raster gốc thành vùng nhỏ trước khi nhập. Hai ảnh phải khớp kích thước và lưới. Không hỗ trợ JPG/PNG, CSV danh sách cảnh hoặc ảnh đa phổ có định dạng khác. Dữ liệu mới cần tương thích với quy trình tiền xử lý huấn luyện (tổng hợp mùa, lọc mây, đồng nhất kênh phổ).

`samples/` chứa hai raster 120×120 lấy trực tiếp từ cùng khung vùng 1 của dữ liệu T1/T2 gốc, không phải dữ liệu mô phỏng. Nút chạy thử tải hai file mẫu; người dùng cũng có thể tải về rồi nhập thủ công.

## Nguồn và kiểm chứng

- Dữ liệu khảo sát tái tạo từ raster Sentinel-2 T1/T2 của nhóm và 5 mô hình `gmm_full__pho__seed*.npz`, scaler và LUT trong `chon_mo_hinh.json`. Khung khảo sát và diện tích vùng ban đầu lấy từ Atlas gốc. Số pixel theo từng mức phiếu của cả 8 khung khớp dữ liệu Atlas gốc. Overview và ảnh màu thật được xuất lại từ raster gốc. Contains modified Copernicus Sentinel data (2020–2026).
- `assets/data.js` chứa dữ liệu khung khảo sát, tham số mô hình seed 0 (Cholesky inverse, hằng số log, mean/std và LUT) và hai file TIFF mẫu mã hóa để chạy khi mở file cục bộ.
- `inference.js` chứa bộ đọc TIFF giới hạn định dạng và tính dự đoán GMM; `app.js` xử lý giao diện. Không cần thư viện CDN.
- Kiểm chứng mẫu T1 14.400/14.400 pixel khớp nhãn tính bằng Python với tham số gốc; bản BigTIFF LZW tiled predictor 2 thử nghiệm cũng cho kết quả khớp. Đã thử chọn vùng, đổi ngưỡng, 3D, ghi chú, phân tích mẫu, upload file và tải CSV trên Chromium với bản xem trước nội tuyến.

## Giới hạn

Kết quả phân vùng/biến động mới là ước lượng seed 0, không phải kết quả hiệu chỉnh diện tích 5 seed toàn vùng. Các số liệu tổng quan (~870 km², 65,8% khớp WorldCover, +43,1 km² tăng ròng hiệu chỉnh) lấy từ nghiên cứu gốc, không được tính lại khi nhập file. Không coi bản đồ lớp phủ là bản đồ địa chính, không xác nhận quy hoạch hoặc biến động ngoài thực địa. Ghi nhận khảo sát lưu trên từng trình duyệt, không có hệ thống tài khoản hay đồng bộ.
