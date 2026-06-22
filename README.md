# Lab 4 - Forecasting và Predictive Analytics cho UCI Appliances

Project Lab 4 xây dựng pipeline dự báo dữ liệu IoT dựa trên bộ dữ liệu **UCI Appliances Energy Prediction**. Bài lab tập trung vào forecasting và predictive analytics: dự báo mức tiêu thụ năng lượng trong tương lai, đánh giá rủi ro vận hành và cung cấp API để gọi mô hình dự báo.

## Mục tiêu

- Tải và chuẩn bị dữ liệu UCI Appliances Energy Prediction.
- Xây dựng đặc trưng chuỗi thời gian như lag feature và rolling feature.
- Huấn luyện mô hình dự báo theo thứ tự thời gian.
- So sánh baseline model và machine learning model.
- Sinh kết quả dự báo, mức rủi ro và khuyến nghị vận hành.
- Triển khai endpoint FastAPI `/forecast` để phục vụ mô hình.

## Pipeline xử lý

```text
UCI Appliances telemetry
-> time-series feature engineering
-> lag / rolling features
-> chronological train/test split
-> baseline forecasting
-> ML forecasting
-> forecast_value
-> risk_level
-> recommendation
-> forecast_log.csv
-> API /forecast
```

## Dataset

Dataset sử dụng: **UCI Appliances Energy Prediction**

- Trang dataset: https://archive.ics.uci.edu/dataset/374/appliances+energy+prediction
- Biến mục tiêu: `Appliances`
- Chu kỳ đo: 10 phút/lần
- File dữ liệu chính: `data/energydata_complete.csv`
- File dữ liệu mẫu: `data/sample_energydata_complete.csv`

Nếu cần tải lại dữ liệu:

```powershell
python src\download_data.py
```

## Cấu trúc thư mục

```text
lab4_aiot_forecasting_predictive_analytics_uci_appliances/
|-- data/
|   |-- energydata_complete.csv
|   `-- sample_energydata_complete.csv
|-- diagrams/
|-- figures/
|-- models/
|-- notebooks/
|   `-- 01_forecasting_predictive_analytics.ipynb
|-- outputs/
|-- src/
|   |-- app.py
|   |-- download_data.py
|   |-- plot_results.py
|   |-- test_api.py
|   |-- test_api_local.py
|   |-- train_forecast.py
|   `-- utils.py
|-- kaggle_lab4_runner.ipynb
|-- KAGGLE_SETUP.md
|-- requirements.txt
|-- run_all.py
|-- SUBMISSION_CHECKLIST.md
`-- README.md
```

## Cài đặt môi trường

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Chạy toàn bộ pipeline

Chạy từng bước:

```powershell
python src\download_data.py
python src\train_forecast.py
python src\plot_results.py
python src\test_api_local.py
```

Hoặc chạy tổng hợp:

```powershell
python run_all.py
```

## Chạy notebook

```powershell
jupyter notebook notebooks\01_forecasting_predictive_analytics.ipynb
```

## Chạy FastAPI

Khởi động API:

```powershell
uvicorn src.app:app --reload
```

Mở tài liệu API:

```text
http://127.0.0.1:8000/docs
```

Test endpoint khi API đang chạy:

```powershell
python src\test_api.py
```

## Kết quả đầu ra

Các file kết quả được lưu trong thư mục `outputs/`, `figures/` và `models/`.

- `outputs/forecast_metrics.json`: chỉ số đánh giá mô hình.
- `outputs/forecast_log.csv`: log kết quả dự báo.
- `outputs/forecast_test_predictions.csv`: dự báo trên tập test.
- `outputs/api_test_result.json`: kết quả test API local.
- `figures/forecast_vs_actual.png`: biểu đồ giá trị thực tế và dự báo.
- `figures/forecast_error_over_time.png`: biểu đồ lỗi dự báo theo thời gian.
- `figures/model_comparison_mae.png`: biểu đồ so sánh MAE giữa các mô hình.
- `models/forecast_model_bundle_v1.joblib`: model đã huấn luyện.

## API chính

Endpoint dự báo:

```text
POST /forecast
```

Kết quả trả về gồm:

- `predicted_value`
- `risk_level`
- `recommendation`
- `safety_note`

Endpoint kiểm tra trạng thái:

```text
GET /health
```

## Ghi chú

Project này là bài thực hành Lab 4 cho nội dung triển khai ứng dụng AI và IoT, tập trung vào forecasting, predictive analytics và triển khai mô hình qua API.
