# Schema Notes — Data Contract M1-2 (Person Detection JSON)

- **Phiên bản schema:** `M1-2-v1`
- **Định dạng:** JSON (UTF-8, `ensure_ascii=False`)
- **Nguồn trích xuất:** `PersonDetector` (`yolov8n.pt`, chỉ lấy class `0` = `person`, `conf = 0.3`, `imgsz = 640`)
- **File mẫu kiểm thử cho M4:** `outputs/detections/sample_S03_100frames.json` (100 frame đầu của `S03-Khách ngồi vào bàn.mp4`)

---

## 1. Cấu trúc JSON tổng quát

```json
{
  "schema_version": "M1-2-v1",
  "video_name": "S03-Khách ngồi vào bàn.mp4",
  "reference_resolution": {
    "width": 1920,
    "height": 1068
  },
  "fps": 30.0,
  "total_frames_exported": 100,
  "timestamp_unit": "seconds",
  "timestamp_formula": "frame_id / fps",
  "coordinate_system": {
    "format": "xyxy_object",
    "fields": ["x1", "y1", "x2", "y2"],
    "unit": "pixel",
    "origin": "top_left (0, 0)",
    "reference": "original_frame_resolution"
  },
  "model": {
    "weights": "yolov8n.pt",
    "class_id": 0,
    "class_name": "person",
    "conf_threshold": 0.3,
    "imgsz": 640
  },
  "frames": [
    {
      "frame_id": 0,
      "timestamp": 0.0,
      "person_count": 0,
      "detections": []
    },
    {
      "frame_id": 1,
      "timestamp": 0.033,
      "person_count": 1,
      "detections": [
        {
          "bbox": {
            "x1": 412.35,
            "y1": 198.12,
            "x2": 589.4,
            "y2": 640.88
          },
          "confidence": 0.8742
        }
      ]
    }
  ]
}
```

---

## 2. Định nghĩa các trường dữ liệu

### Cấp gốc (Metadata + Frames)

| Trường | Kiểu dữ liệu | Mô tả |
|---|---|---|
| `schema_version` | `string` | Phiên bản data contract (`"M1-2-v1"`). |
| `video_name` | `string` | Tên file video nguồn (UTF-8, giữ nguyên tên file gốc). |
| `reference_resolution` | `object` | Độ phân giải ảnh gốc dùng làm hệ quy chiếu tọa độ: `{"width": int, "height": int}`. |
| `fps` | `float` | Tốc độ khung hình của video (làm tròn 3 chữ số thập phân; toàn bộ dataset `S01`–`S09` là `30.0`). |
| `total_frames_exported` | `int` | Tổng số phần tử trong mảng `frames` (`== len(frames)`). |
| `timestamp_unit` | `string` | Đơn vị thời gian của trường `timestamp` (`"seconds"`). |
| `timestamp_formula` | `string` | Công thức tính thời gian (`"frame_id / fps"`). |
| `coordinate_system` | `object` | Mô tả định dạng bbox (`xyxy_object`), đơn vị (`pixel`), gốc tọa độ (`top_left (0, 0)`). |
| `model` | `object` | Tham số mô hình YOLO dùng để sinh dữ liệu (`weights`, `class_id`, `class_name`, `conf_threshold`, `imgsz`). |
| `frames` | `array<object>` | Danh sách kết quả theo từng frame, sắp xếp tăng dần theo `frame_id`. |

### Cấp từng frame (`frames[]`)

| Trường | Kiểu dữ liệu | Mô tả |
|---|---|---|
| `frame_id` | `int` | Chỉ số frame bắt đầu từ `0` (`0, 1, 2, ...`). |
| `timestamp` | `float` | Mốc thời gian tính từ đầu video, đơn vị **giây (`seconds`)**. |
| `person_count` | `int` | Số người phát hiện được trong frame (`== len(detections)`). Frame không có người vẫn được ghi đầy đủ với `person_count: 0` và `detections: []`. |
| `detections` | `array<object>` | Danh sách bounding box và độ tin cậy của từng người trong frame. |

### Cấp từng đối tượng người (`frames[].detections[]`)

| Trường | Kiểu dữ liệu | Mô tả |
|---|---|---|
| `bbox` | `object` | Đối tượng gồm 4 tọa độ `x1`, `y1`, `x2`, `y2` (`float`, làm tròn 2 chữ số thập phân). |
| `bbox.x1` | `float` | Tọa độ X cạnh trái (`0.0 <= x1 <= x2 <= width`). |
| `bbox.y1` | `float` | Tọa độ Y cạnh trên (`0.0 <= y1 <= y2 <= height`). |
| `bbox.x2` | `float` | Tọa độ X cạnh phải (`0.0 <= x1 <= x2 <= width`). |
| `bbox.y2` | `float` | Tọa độ Y cạnh dưới (`0.0 <= y1 <= y2 <= height`). |
| `confidence` | `float` | Độ tin cậy nhận diện trong đoạn `[0.0, 1.0]`, làm tròn 4 chữ số thập phân (lọc theo `conf_threshold = 0.3`). |

---

## 3. Quy ước thời gian, độ phân giải và tọa độ

1. **Đơn vị thời gian (`timestamp`):**
   - Đơn vị: **giây (`seconds`)**.
   - Công thức: `timestamp = round(frame_id / fps, 3)` (độ phân giải `1 ms`).
   - Ví dụ tại `fps = 30.0`: `frame_id = 0 -> 0.0`, `frame_id = 1 -> 0.033`, `frame_id = 30 -> 1.0`.

2. **Độ phân giải tham chiếu (`reference_resolution`):**
   - Toàn bộ 9 video `S01`–`S09` đều có kích thước gốc **`1920 × 1068` pixel** (`30.0 FPS`).
   - Mặc dù YOLOv8 chạy suy luận nội bộ ở `imgsz = 640`, Ultralytics tự quy đổi ngược toàn bộ bounding box về kích thước frame gốc trước khi xuất; do đó M4 dùng trực tiếp hệ tọa độ `reference_resolution` (`1920 × 1068`) mà **không cần nhân hệ số scale lại**.

3. **Hệ tọa độ và cách tính `bbox`:**
   - Chuẩn ảnh OpenCV: gốc `(0, 0)` ở **góc trên-trái**, trục `X` tăng sang phải (`0 → width`), trục `Y` tăng xuống dưới (`0 → height`).
   - Giá trị tọa độ đã được kẹp biên trong `[0.0, width]` và `[0.0, height]`, đảm bảo `x1 <= x2` và `y1 <= y2`.
   - Công thức dẫn xuất thường dùng phía M4:
     - Kích thước box: `box_w = x2 - x1`, `box_h = y2 - y1`
     - Tâm box: `cx = (x1 + x2) / 2`, `cy = (y1 + y2) / 2`
     - Điểm chân (foot point): `(cx, y2)`

---

## 4. Ví dụ đọc dữ liệu phía M4 (Python)

```python
import json
from pathlib import Path

data = json.loads(Path("outputs/detections/sample_S03_100frames.json").read_text(encoding="utf-8"))
width = data["reference_resolution"]["width"]
height = data["reference_resolution"]["height"]

for frame in data["frames"]:
    fid = frame["frame_id"]
    ts = frame["timestamp"]
    count = frame["person_count"]
    for det in frame["detections"]:
        b = det["bbox"]
        x1, y1, x2, y2 = b["x1"], b["y1"], b["x2"], b["y2"]
        conf = det["confidence"]
```

---

## 5. Quy tắc phối hợp với M4

- **Kiểm tra mẫu trước:** Gửi file `outputs/detections/sample_S03_100frames.json` kèm tài liệu này để M4 chạy thử parser và xác nhận đọc đúng tên trường, hệ tọa độ và đơn vị thời gian.
- **Thống nhất trước khi thay đổi:** Mọi thay đổi về tên trường, kiểu dữ liệu `bbox`, đơn vị `timestamp`, hoặc bổ sung trường mới (ví dụ `track_id` từ ByteTrack) cần thống nhất trước với M4 và nâng `schema_version` (ví dụ `M1-2-v2`).
