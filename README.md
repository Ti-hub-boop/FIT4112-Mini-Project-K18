# FIT4112 · Từ dữ liệu đến insight

Mini Project giữa kỳ K18 · Dữ liệu lớn và Khai phá dữ liệu

| Hướng | Phân tích | Notebook có kết quả | Slide |
|---|---|---|---|
| HTTT | Apriori, RFM và phân cụm K-Means | [HTTT](HTTT.ipynb) | [PowerPoint](HTTT.pptx) |
| PTPM | Apriori, FP-Growth và dự báo PM2.5 | [PTPM](PTPM.ipynb) | [PowerPoint](PTPM.pptx) |

## Kết quả chính

- Tám giỏ có trứng đều chứa gạo nhưng chỉ thuộc ba khách. Cần kiểm tra trên khách mới trước khi áp dụng gợi ý bán kèm.
- Với bốn cụm, 24 trong 96 khách đóng góp 82,17% tổng tiền.
- Apriori và FP-Growth cho cùng kết quả ở năm ngưỡng support. Random Forest giảm MAE khoảng 18,9% trên 160 giờ kiểm tra so với cách dùng số đo gần nhất.

Các kết quả dựa trên dữ liệu giả lập, phục vụ thực hành. Hai bộ dữ liệu bán lẻ được phân tích độc lập.

## Chạy lại

Tải [gói đầy đủ](FIT4112_K18_HaiHuong.zip), giải nén và mở terminal trong thư mục HTTT hoặc PTPM. Dùng Python 3.12.

```shell
python -m pip install -r requirements.txt
python run.py
python verify.py
```

Mỗi thư mục có README.md chứa báo cáo, DEMO.md chứa phân công trình bày, Notebook.html để đọc ngoại tuyến, dữ liệu và kết quả. Khi chạy Jupyter, dùng notebook trong thư mục đã giải nén để giữ đúng đường dẫn dữ liệu.

AI hỗ trợ viết mã, chạy thử, phân tích và soạn tài liệu. Mã kiểm tra đối chiếu các chỉ số với dữ liệu và bảng kết quả.
