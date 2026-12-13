# PySpark MinHashLSH — Tìm Cặp Ngày Tương Đồng

> _Dự án giữa kỳ môn **Xử lý dữ liệu lớn (Mining Massive Data Sets)**_

Mục tiêu là tìm các cặp ngày có tập hợp các mặt hàng được mua tương đồng nhau theo độ đo **Jaccard Similarity** (ngưỡng mặc định $s \ge 0.5$) và so sánh hiệu năng giữa hai hướng tiếp cận trên **PySpark** với $s \in [0.0, 1.0]$ (bước nhảy `0.1`).

---

## Cấu trúc thư mục

```text
pyspark-minhashlsh-similarity/
├── notebooks/
│   └── minhash_similarit.ipynb    # Notebook cài đặt, thực nghiệm và trực quan hóa
└── README.md
```

---

## Dữ liệu & Tiền xử lý

Dữ liệu (`baskets.csv`, lưu trên Google Drive) được xử lý qua lớp `DatasetManager` trong [minhash_similarity.ipynb](notebooks/minhash_similarity.ipynb):

- Đọc dữ liệu bằng PySpark DataFrame, loại bỏ dòng thiếu/trùng lặp.
- Chuẩn hóa cột `Date` và gom nhóm các mặt hàng phân biệt theo từng ngày (`collect_set`).

---

## Hai hướng tiếp cận

1. **MinHashLSH (`MinHashSimilarityFinder`):**
   - Vector hóa tập mặt hàng thành binary vector bằng `CountVectorizer`.
   - Dùng `pyspark.ml.feature.MinHashLSH` (thử nghiệm với 5, 10, 20 hash tables) và `approxSimilarityJoin` để tìm các cặp ngày tương đồng.
2. **Brute Force (`BruteForceSimilarityFinderRDD`):**
   - Chuyển dữ liệu sang PySpark RDD, dùng `cartesian` để duyệt toàn bộ các cặp ngày có thể và tính chính xác độ tương đồng Jaccard.

---

## Thực nghiệm & Trực quan hóa

- So sánh thời gian chạy của **Brute Force (RDD)** và **MinHashLSH** (5, 10, 20 tables) qua hai kịch bản: tính cả bước vector hóa/fit mô hình ở mỗi ngưỡng và chỉ vector hóa/fit một lần duy nhất.
- Trực quan hóa bằng `matplotlib`: biểu đồ đường so sánh thời gian chạy (`plot_run_times`) và biểu đồ cột so sánh số lượng cặp tìm được (`plot_result_pairs`).
- **Nhận xét chung:** MinHashLSH chạy nhanh hơn Brute Force nhưng là thuật toán xấp xỉ nên có thể bỏ sót một số cặp; tăng số lượng bảng băm giúp cải thiện độ phủ (recall).

---

## Hướng dẫn chạy

1. Tải `baskets.csv` lên Google Drive và mở [minhash_similarity.ipynb](notebooks/minhash_similarity.ipynb) trên Google Colab.
2. Cập nhật biến `DATA_PATH` trỏ đến đường dẫn file `baskets.csv` trên Drive.
3. Chạy lần lượt các cell trong notebook (sử dụng PySpark `3.5.5`).
