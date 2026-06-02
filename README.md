# Bank Loan Behavior Analysis & Risk Dashboard (Power BI)

[![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Data Science](https://img.shields.io/badge/Data_Science-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/QuangHuy1108/financial-credit-risk-bi-dashboard)
[![Basel II/III](https://img.shields.io/badge/Basel_Compliance-Blue?style=for-the-badge&logo=securityscorecard&logoColor=white)](#)

> **Đề tài:** Phân tích dữ liệu ngân hàng về hành vi vay vốn khách hàng bằng Power BI  
> **Institution:** Trường Đại học Nguyễn Tất Thành (Nguyen Tat Thanh University) - Khoa Công nghệ thông tin  
> **Chuyên ngành:** Khoa học dữ liệu (Data Science)  
> **Sinh viên thực hiện:** Trương Trần Quang Huy (MSSV: 2311559269)  
> **Giảng viên hướng dẫn:** ThS. Phạm Đình Tài  

---

## 📝 Tóm tắt đề tài / Abstract

Trước áp lực nợ xấu gia tăng (đạt 4,75% tại Việt Nam nửa đầu 2024), các báo cáo bằng bảng tính truyền thống bộc lộ độ trễ lớn và thiếu tính tương tác. Nhằm giải quyết vấn đề này, đề tài ứng dụng hệ sinh thái **Microsoft Power BI** để xây dựng hệ thống cảnh báo sớm và hỗ trợ ra quyết định thông minh về quản trị rủi ro tín dụng.

Nghiên cứu đã chuẩn hóa tập dữ liệu LendingClub quy mô **890.000 dòng** bằng quy trình ETL (Power Query), thiết lập mô hình **Star Schema** tối ưu và xây dựng thư viện tính toán **DAX** nâng cao. Sản phẩm cốt lõi **"Bank Loan Analytics Dashboard"** giúp rút ngắn thời gian lập báo cáo từ hàng tuần xuống vài phút, đồng thời bóc tách được các "Insight" định lượng có giá trị cao.

---

## 🛠️ Công nghệ & Kỹ thuật áp dụng / Technology Stack

- **Platform:** Microsoft Power BI Desktop & Power BI Service
- **ETL Tool:** Power Query (Ngôn ngữ M) để làm sạch, trích xuất và biến đổi dữ liệu.
- **Data Modeling:** Kiến trúc Lược đồ hình sao (**Star Schema**) giúp tối ưu hóa hiệu năng truy vấn của Engine VertiPaq (In-Memory Columnar Database).
- **Calculation Engine:** Ngôn ngữ **DAX** (Data Analysis Expressions) để xây dựng hệ thống các thước đo (Measures) tính toán động theo ngữ cảnh lọc.
- **Database/Data Sources:** CSV files (LendingClub dataset), Excel (VN banks dataset), SQL Server.
- **Security:** Phân quyền bảo mật cấp dòng (**Row-Level Security - RLS**).

---

## 📐 Kiến trúc Mô hình Dữ liệu / Data Modeling

Mô hình dữ liệu được thiết kế theo chuẩn **Star Schema** tối ưu hiệu suất truy vấn:
- **Fact Table:** `LOANS_FACT` (Chứa các giao dịch vay vốn, số tiền giải ngân, lãi suất, trạng thái nợ, v.v.)
- **Dimension Tables:**
  - `BORROWER_DIMENSION`: Thông tin chi tiết về khách hàng (thâm niên, loại hình sở hữu nhà, thu nhập...).
  - `DATE_DIMENSION`: Chi tiết thời gian (ngày, tháng, quý, năm) để phân tích xu hướng.
  - `GEOGRAPHIC_DIMENSION`: Phân vùng địa lý và kinh tế vùng miền.
  - `LOANS_DIMENSION`: Các thuộc tính khoản vay (kỳ hạn, mục đích vay, xếp hạng tín dụng...).

---

## 📊 Các Trang Dashboard Cốt Lõi / Core Dashboard Pages

Dự án được thiết kế phân cấp từ tổng quan đến chi tiết dựa trên nguyên lý tâm lý học nhận thức:

1. **Executive Overview (Bức tranh toàn cảnh hệ thống):**
   - Theo dõi các KPI cốt lõi: Tổng dư nợ giải ngân, Tổng số hồ sơ vay, Tổng doanh thu từ lãi suất, và Tỷ lệ nợ xấu (NPL).
   - Biểu đồ xu hướng nợ và phân bổ theo thời gian thực giúp ban điều hành có cái nhìn trực diện nhất về hiệu năng sử dụng vốn.

2. **Risk Analysis (Phân tích Rủi ro & Hạng tín dụng):**
   - Đánh giá chi tiết rủi ro vỡ nợ thông qua các chỉ số: Xác suất vỡ nợ (PD), Tỷ lệ nợ trên thu nhập (DTI), Hệ số nợ trên tổng tài sản (TLTA).
   - Trực quan hóa mối tương quan chặt chẽ giữa Hạng tín dụng (Grade A-G) và tỷ lệ vỡ nợ.

3. **Customer Analysis (Hành vi & Nhân khẩu học):**
   - Bóc tách mối quan hệ giữa thâm niên công tác, hình thức sở hữu nhà (nhà thuê vs nhà thế chấp) và mức độ rủi ro tín dụng.
   - Cá nhân hóa các đề xuất sản phẩm dựa trên hành vi chi tiêu và điểm FICO/CIC của từng nhóm khách hàng.

4. **Geographic Analysis (Phân bổ Rủi ro Địa lý):**
   - Sử dụng Map Visualization để khoanh vùng rủi ro theo vùng miền, tỉnh thành hoặc các bang (đối với dữ liệu US).
   - Nhận diện các "điểm nóng" tín dụng để điều chỉnh chính sách cấp tín dụng cục bộ.

5. **US vs VN Macroeconomic Comparison (Đối chiếu Vĩ mô):**
   - Tích hợp tính năng Drill-down đối chiếu trực diện giữa thị trường nợ tiêu dùng/thẻ tín dụng Hoa Kỳ và cấu trúc nợ bất động sản/sản xuất tại Việt Nam giai đoạn 2024-2025.

---

## 💡 Kết quả Định lượng & Insights Thực tiễn / Key Findings

- **Phân lớp rủi ro cực kỳ rõ rệt:** Khách hàng xếp hạng **Grade G** có tỷ lệ nợ xấu lên tới **31%**, cao gấp **5 lần** so với nhóm an toàn **Grade A** (chỉ 6%).
- **Hành vi mục đích vay vốn:** Vay nhằm mục đích **"Thanh toán thẻ tín dụng"** (Debt Consolidation / Credit Card) chiếm tới **45%** tổng dư nợ xấu toàn danh mục.
- **Ảnh hưởng từ nhân khẩu học:** Khách hàng đang ở **nhà thuê** (Rent) có rủi ro vỡ nợ cao hơn **8%** so với nhóm đã có nhà thế chấp (Mortgage/Own).
- **Tối ưu hóa vận hành:** Rút ngắn thời gian kết xuất báo cáo rủi ro tín dụng định kỳ từ **20 - 40 ngày** (phương pháp thủ công) xuống chỉ còn **vài phút** nhờ hệ thống làm sạch dữ liệu tự động hóa qua Power Query.

---

## 📂 Cấu trúc Thư mục Dự án / Folder Structure

```text
├── dataset core/                          # Thư mục chứa tập dữ liệu thực nghiệm
│   ├── BORROWER_DIMENSION.csv             # Bảng chiều thông tin người vay
│   ├── DATE_DIMENSION.csv                 # Bảng chiều thời gian
│   ├── GEOGRAPHIC_DIMENSION.csv           # Bảng chiều địa lý
│   ├── LOANS_DIMENSION.csv                # Bảng chiều thuộc tính khoản vay
│   ├── LOANS_FACT.csv                     # Bảng sự kiện khoản vay
│   └── VN banks dataset (updated).xlsx    # Dữ liệu vĩ mô ngân hàng Việt Nam
├── Bank_Loan_Risk_Dashboard.pbix          # File Power BI Dashboard chính
├── Bank_Loan_Behavior_Analysis_Report.docx# Báo cáo đồ án chi tiết (Word)
├── Bank_Loan_Behavior_Analysis_Report.pdf # Báo cáo đồ án chi tiết (PDF)
├── README.md                              # Tài liệu hướng dẫn dự án
└── .gitignore                             # Cấu hình bỏ qua các file tạm
```

---

## 🚀 Hướng dẫn Sử dụng / How to Run

1. **Yêu cầu hệ thống:** Cài đặt phần mềm **Microsoft Power BI Desktop** (khuyến nghị phiên bản mới nhất).
2. **Mở dự án:** Khởi chạy file `Bank_Loan_Risk_Dashboard.pbix` bằng Power BI Desktop.
3. **Liên kết dữ liệu (nếu cần):** Nếu Power BI báo lỗi không tìm thấy nguồn dữ liệu, vào mục **Home** -> **Transform Data** -> **Data Source Settings** và trỏ lại đường dẫn đến các file CSV/Excel trong thư mục `dataset core/`.
4. **Tương tác:** Sử dụng các bộ lọc (Slicers) ở góc trên/bên cạnh mỗi trang để lọc dữ liệu theo năm, hạng tín dụng, hoặc chi nhánh. Nhấp đúp vào các biểu đồ để thực hiện thao tác **Drill-down** xem chi tiết.

---

## 📝 Bản quyền & Giấy phép / Credits

Dự án này là sản phẩm Đồ án Cơ sở thực hiện bởi sinh viên **Trương Trần Quang Huy** dưới sự hướng dẫn chuyên môn của **ThS. Phạm Đình Tài** tại **Trường Đại học Nguyễn Tất Thành**. Mọi hành vi sao chép hay tái sử dụng nghiên cứu cho mục đích học thuật vui lòng trích dẫn nguồn đầy đủ.
