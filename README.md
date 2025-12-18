
# Phân Tích Tương Đồng Cấu Trúc Protein 3D Sử Dụng Graph Neural Network (GNN)

Dự án này thực hiện một quy trình hoàn chỉnh để biểu diễn và so sánh cấu trúc không gian 3D của protein dưới dạng đồ thị, sau đó huấn luyện mô hình **Graph Neural Network (GNN)** để học các embedding (biểu diễn vector) nhằm phân loại và đánh giá mức độ tương đồng cấu trúc giữa các protein.

## 🧬 Quy Trình Chính
1.  **Tiền xử lý PDB**: Tải file `.pdb`, làm sạch, trích xuất amino acid.
2.  **Chuyển đổi thành Đồ thị**: Protein → Đồ thị, node là amino acid, cạnh là liên kết không gian (< 8Å).
3.  **Tạo Đặc trưng**: Node feature gồm mã one-hot (20D) + tính chất hóa lý (4D).
4.  **Huấn luyện GNN**: Dùng kiến trúc GCN 3 lớp để học Node và Graph Embeddings.
5.  **So sánh**: Dùng Cosine Similarity & Euclidean Distance để đánh giá độ tương đồng.

## 🛠️ Công Nghệ & Thư Viện

*   **Ngôn ngữ**: Python
*   **Xử lý dữ liệu sinh học**: `Biopython`, `biopandas`
*   **Thao tác dữ liệu**: `pandas`, `numpy`
*   **Xây dựng và xử lý đồ thị**: `networkx`
*   **Học sâu & GNN**: `PyTorch`, `PyTorch Geometric` (`torch_geometric`)
*   **Trực quan hóa**: `matplotlib`, `seaborn`
*   **Tính toán khoảng cách**: `scikit-learn`

## 🚀 Cách Chạy
1.  **Cài đặt**: `pip install torch torch-geometric biopython pandas networkx`
2.  **Chạy mã**: Mở và chạy tuần tự file `Protein3D_Similarity_GNN.ipynb` (Colab/Jupyter).

## 📊 Kết Quả Nổi Bật
-   Mô hình đạt **100% accuracy** phân loại 3 protein mẫu.
-   **Graph Embeddings** phân biệt rõ protein điều hòa (1APH) và bảo vệ (1FD3, 1IJV):
    -   Cosine(1FD3, 1IJV) = **0.995** (rất tương đồng).
    -   Cosine(1APH, 1IJV) = **-0.895** (rất khác biệt).
