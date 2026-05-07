# Marketing Campaign Performance

English below.

## Tổng quan

Repository này chứa một quy trình phân tích hiệu quả chiến dịch marketing ở quy mô gọn nhẹ, được xây dựng xoay quanh dữ liệu CSV gốc, notebook Jupyter, dashboard Power BI và tài liệu trình bày. Mục tiêu của repo là thể hiện luồng làm việc từ dữ liệu thô đến dữ liệu đã xử lý, sau đó dùng kết quả cho dashboard và slide báo cáo.

## Cấu trúc repository

Dự án được tổ chức theo hướng tách rõ dữ liệu gốc, phần phân tích bằng notebook và các đầu ra báo cáo. Cách chia này giúp repository dễ đọc hơn, dễ bảo trì hơn và thuận tiện hơn khi bàn giao hoặc dùng làm portfolio.

```text
marketing_campaign_performance/
|-- data/
|   |-- raw/
|   |   `-- Marketing.csv
|   `-- processed/
|       `-- marketing_data_processed.csv
|-- notebook/
|   `-- campaign_performance_analysis.ipynb.ipynb
`-- report/
    |-- powerbi/
    |   `-- REPORT_MKT.pbix
    `-- slide/
        |-- slide_PDF.pptx
        `-- slide_report.pdf
```

## Mô tả các thư mục

Thư mục `data/raw/` lưu bộ dữ liệu nguồn ban đầu dùng cho phân tích. Thư mục `data/processed/` dùng để chứa dữ liệu đã được làm sạch, chuẩn hóa và bổ sung các KPI sau khi chạy notebook.

Thư mục `notebook/` chứa notebook phân tích chính. Đây là nơi dữ liệu được đọc vào, kiểm tra, xử lý, tạo thêm các trường phân tích và tính toán những chỉ số quan trọng phục vụ báo cáo.

Thư mục `report/` chứa các đầu ra phục vụ trình bày, bao gồm file Power BI và slide thuyết trình.

## Quy trình phân tích

Luồng xử lý trong repo bắt đầu bằng việc đọc file `data/raw/Marketing.csv`, sau đó kiểm tra cấu trúc dữ liệu, thống kê mô tả và kiểu dữ liệu của từng cột. Sau bước khảo sát ban đầu, notebook chuẩn hóa tên chiến dịch, chuyển đổi trường ngày tháng và tạo thêm các trường phân tích như `platform` và `campaign_level`.

Tiếp theo, notebook tính các KPI cốt lõi như `CTR`, `Conversion_Rate`, `CPC`, `CAC`, `ROMI` và `AOV`. Kết quả sau xử lý được xuất ra `data/processed/marketing_data_processed.csv` để có thể tiếp tục dùng cho Power BI hoặc các bước báo cáo khác.

## Định nghĩa KPI

Notebook sử dụng các công thức cơ bản để đo lường hiệu quả marketing, đồng thời có xử lý trường hợp chia cho 0 để tránh tạo ra giá trị không hợp lệ trong quá trình phân tích.

- `CTR = clicks / impressions`
- `Conversion_Rate = orders / clicks`
- `CPC = mark_spent / clicks`
- `CAC = mark_spent / orders`
- `ROMI = (revenue - mark_spent) / mark_spent`
- `AOV = revenue / orders`

## Đánh giá hiện trạng repository

Nhìn tổng thể, cấu trúc thư mục hiện tại là ổn cho một dự án phân tích nhỏ vì đã tách được dữ liệu đầu vào, nơi xử lý phân tích và các sản phẩm báo cáo. Điểm yếu chính trước đó nằm ở phần tài liệu chưa rõ ràng, notebook thiếu phần diễn giải và đường dẫn dữ liệu trong notebook chưa đúng với cây thư mục thực tế.

Hiện tại các điểm đó đã được chỉnh lại để repo dễ hiểu hơn khi người khác mở vào, đồng thời thuận tiện hơn cho việc demo hoặc bàn giao.


## File quan trọng

- [Notebook](./notebook/demo.ipynb)
- [Processed data](./data/processed/marketing_data_processed.csv)
- [Power BI report](./report/powerbi/REPORT_MKT.pbix)

## Overview

This repository contains a compact marketing campaign performance analysis workflow built around a raw CSV dataset, a Jupyter notebook, a Power BI dashboard, and presentation materials. Its purpose is to show a clear flow from raw data to processed data, and then reuse the result in dashboards and reporting slides.

## Repository Structure

The project is organized so that raw data, notebook analysis, and reporting outputs are clearly separated. This structure makes the repository easier to understand, maintain, and present in a portfolio or handoff context.

```text
marketing_campaign_performance/
|-- data/
|   |-- raw/
|   |   `-- Marketing.csv
|   `-- processed/
|       `-- marketing_data_processed.csv
|-- notebook/
|   `-- campaign_performance_analysis.ipynb.ipynb
`-- report/
    |-- powerbi/
    |   `-- REPORT_MKT.pbix
    `-- slide/
        |-- slide_PDF.pptx
        `-- slide_report.pdf
```

## Folder Description

The `data/raw/` folder stores the original source dataset used for analysis. The `data/processed/` folder is intended for cleaned, standardized, and enriched outputs generated after running the notebook.

The `notebook/` folder contains the main analysis notebook. This is where the data is loaded, inspected, transformed, enriched with derived fields, and used to calculate key performance metrics for reporting.

The `report/` folder stores reporting deliverables, including the Power BI file and presentation slides.

## Analysis Workflow

The workflow starts by loading `data/raw/Marketing.csv`, then reviewing the dataset structure, descriptive statistics, and column data types. After the initial inspection, the notebook standardizes campaign names, converts the date field, and creates analytical fields such as `platform` and `campaign_level`.

Next, the notebook calculates core KPIs such as `CTR`, `Conversion_Rate`, `CPC`, `CAC`, `ROMI`, and `AOV`. The processed result is then exported to `data/processed/marketing_data_processed.csv` so it can be reused in Power BI or in later reporting steps.

## KPI Definitions

The notebook uses common marketing performance formulas and includes divide-by-zero handling to avoid invalid values during analysis.

- `CTR = clicks / impressions`
- `Conversion_Rate = orders / clicks`
- `CPC = mark_spent / clicks`
- `CAC = mark_spent / orders`
- `ROMI = (revenue - mark_spent) / mark_spent`
- `AOV = revenue / orders`

## Repository Assessment

Overall, the folder structure is already suitable for a small analytics project because it separates source data, analysis work, and reporting deliverables. The main weaknesses were unclear documentation, missing notebook narrative, and an input data path that did not match the actual folder structure.

Those issues have now been addressed so the repository is easier to understand, easier to demo, and more convenient to hand off to someone else.


## Main Files

- [Notebook](./notebook/demo.ipynb)
- [Processed data](./data/processed/marketing_data_processed.csv)
- [Power BI report](./report/powerbi/REPORT_MKT.pbix)
