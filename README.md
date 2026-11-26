# YOLO_OpenCV

## 1. Giới thiệu

Dự án thiết lập môi trường Python thống nhất để sử dụng OpenCV và mô hình YOLO.

## 2. Yêu cầu hệ thống

- Python 3.10 trở lên
- pip
- macOS, Windows hoặc Linux

## 3. Lấy mã nguồn dự án

Di chuyển vào thư mục dự án:

```bash
cd ~/03_Source_Code/YOLO_OpenCV
```

## 4. Tạo môi trường ảo

### macOS/Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### Windows

```bash
python -m venv .venv
.venv\Scripts\activate
```

## 5. Cài đặt thư viện

Cập nhật pip:

```bash
python -m pip install --upgrade pip
```

Cài đặt thư viện:

```bash
python -m pip install -r requirements.txt
```

Kiểm tra các thư viện:

```bash
python -m pip check
```

## 6. Chạy chương trình kiểm tra

```bash
python test_environment.py
```

Kết quả mong đợi:

- Environment is ready!
- OpenCV version được hiển thị.
- Pandas version được hiển thị.
- YOLO library imported successfully!

## 7. Danh sách thư viện

Các thư viện chính:

- ultralytics
- opencv-python
- pandas

Phiên bản cụ thể của các thư viện được lưu trong `requirements.txt`.

## 8. Cập nhật danh sách thư viện

Khi cài thêm hoặc thay đổi thư viện, chạy:

```bash
python -m pip freeze > requirements.txt
```

## 9. Lưu ý

- Không đưa thư mục `.venv` lên GitHub.
- Mỗi thành viên cần tự tạo môi trường ảo trên máy của mình.
- Cần kích hoạt môi trường ảo trước khi cài đặt hoặc chạy chương trình.
- Nếu sử dụng Windows, hãy dùng các lệnh tương ứng trong hướng dẫn Windows.

