# 🎬 Hadoop WordCount – Movie Analytics

## Giới thiệu
Dự án ứng dụng **Apache Hadoop MapReduce** để phân tích dữ liệu lượt xem phim.  
Đây là bài tập thực hành môn **Big Data And Its Applications – Lecture 03**.

## Mục tiêu
- Cài đặt và cấu hình Hadoop trên Ubuntu (WSL2)
- Cấu hình HDFS (Hadoop Distributed File System)
- Tự viết và deploy ứng dụng WordCount bằng Java

## Công nghệ sử dụng
- Apache Hadoop 3.4.1
- Java 11 (OpenJDK)
- HDFS
- MapReduce
- Ubuntu 22.04 (WSL2 trên Windows)

## Cấu trúc dự án
hadoop-wordcount-movie/
├── WordCount.java       # Source code MapReduce
├── input/
│   └── movies.txt       # Dữ liệu lượt xem phim
└── README.md

## Dữ liệu đầu vào
File `input/movies.txt` chứa 50 dòng ghi lại lượt xem phim:
Avengers_EndGame
Titanic
Moana
Inception
...

## Kết quả đầu ra
Sau khi chạy MapReduce, kết quả thống kê:

| Phim | Số lượt xem |
|------|-------------|
| Avengers_EndGame | 11 |
| Moana | 10 |
| Titanic | 9 |
| The_Dark_Knight | 8 |
| Inception | 7 |
| Interstellar | 6 |

## Hướng dẫn chạy

### 1. Khởi động HDFS
```bash
start-dfs.sh
jps  # Kiểm tra NameNode, DataNode đang chạy
```

### 2. Upload dữ liệu lên HDFS
```bash
hadoop fs -mkdir -p /user/<username>/movies-input
hadoop fs -put input/movies.txt /user/<username>/movies-input/
```

### 3. Compile WordCount.java
```bash
mkdir wordcount_classes
javac -classpath $(hadoop classpath) -d wordcount_classes WordCount.java
jar -cvf wordcount.jar -C wordcount_classes/ .
```

### 4. Chạy WordCount
```bash
hadoop jar wordcount.jar WordCount \
  /user/<username>/movies-input \
  /user/<username>/movies-output
```

### 5. Xem kết quả
```bash
hadoop fs -cat /user/<username>/movies-output/part-r-00000
```

### 6. Xem trên HDFS Web UI
Mở trình duyệt: `http://localhost:9870`  
Vào **Utilities → Browse the file system**

## Giải thích MapReduce
INPUT (movies.txt)
↓
MAP PHASE
Đọc từng dòng → tạo cặp (tên phim, 1)
"Avengers_EndGame" → 1
"Titanic"          → 1
...
↓
SHUFFLE & SORT
Gom nhóm các tên phim giống nhau
"Avengers_EndGame" → [1,1,1,1,1,1,1,1,1,1,1]
...
↓
REDUCE PHASE
Cộng tổng từng nhóm
"Avengers_EndGame" → 11
...
↓
OUTPUT (part-r-00000)


