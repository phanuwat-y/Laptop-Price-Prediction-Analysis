# Laptop Price Prediction Analysis (Pakistan E-commerce Data)
วิเคราะห์ปัจจัยที่มีผลต่อราคา Laptop และสร้างโมเดลทำนายราคา

## เครื่องมือที่ใช้
- Python (Pandas, Matplotlib, Seaborn, Sklearn)
- Statistical Analysis

## Key Insights
- Ram เป็นตัวแปรที่มีอิทธิพลต่อราคาสูงที่สุด (correlation = 0.59) ตามมาด้วย SSD (correlation = 0.52)
- ตัวแปรอื่น ๆ เช่น แบรนด์ และ core ก็มีส่วนช่วยในการเพิ่มความแม่นยำให้กับโมเดล
![Correlation Map](images/correlation_heatmap.png)

## Model Performance
- R-squared Score: 0.5341 โมเดลทำนายราคาได้ประมาณ 53 %
- Mean Absolute Error (MAE): 5,877.65 บาท
- โมเดลมีความแม่นยำสูงในกลุ่ม laptop ราคาประมาณ 15,000 บาท ถึง 30,000 บาท และจะมีความคาดเคลื่อนสูงขึ้นในกลุ่ม laptop ที่ราคาสูง
![Prediction Plot](images/prediction_plot.png)

## วิธีใช้งาน
1. เข้าโฟลเดอร์ `notebook/` เพื่อดูขั้นตอนการทำ Data Cleaning/ Handling Outliers และการวิเคราะห์ทางสถิติ