KHÁNH LINH NUTRIWORLD: Trung tâm Nghiên cứu Dinh dưỡng 3D
Bài tập lớn môn Lập trình Khoa học Dữ liệu. Dự án gồm hai phần:
Notebook Python (Google Colab): ghép, làm sạch và phân tích dữ liệu dinh dưỡng USDA FoodData Central (Foundation Foods).
Web 3D tương tác (một file HTML): biến dữ liệu đã làm sạch thành một "tòa nhà nghiên cứu" gồm 8 phòng chức năng, trong đó phòng Data Lab thực hành lại các bước tiền xử lý, thống kê, tương quan và hồi quy tuyến tính ngay trên trình duyệt.
1. Mục tiêu
Tra cứu, lọc và so sánh thực phẩm theo năng lượng và ba chất đa lượng (protein, chất béo, carbohydrate) trên 100 g.
Thực hành quy trình khoa học dữ liệu: tiền xử lý, thống kê mô tả, phân phối, tương quan Pearson, hồi quy tuyến tính có chia train/test.
Trình bày kết quả theo cách trực quan, dễ tiếp cận.
2. Dữ liệu
Nguồn: USDA FoodData Central (https://fdc.nal.usda.gov/download-datasets), dùng 4 file: food.csv, food_nutrient.csv, nutrient.csv, food_category.csv.
Phạm vi: chỉ giữ data_type = foundation_food (giá trị chuẩn trên 100 g, tránh một món bị đếm nhiều lần do nhiều mẫu con).
Kích thước: 429 dòng sau khi ghép, gộp các tên món trùng bằng giá trị trung bình (groupby("description").mean()), còn 380 món trong foods_clean.csv.
Biến:
Cột	             Ý nghĩa	                    Đơn vị
description	   Tên thực phẩm	
category	     Nhóm thực phẩm theo USDA	
energy_kcal	   Năng lượng	                     kcal/100 g
protein_g	     Protein	                       g/100 g
fat_g	         Chất béo tổng	                 g/100 g
carbs_g	       Carbohydrate (by difference)	   g/100 g


Mã chất dinh dưỡng: Energy 1008 (thiếu thì lấy 2048, rồi 2047 theo hệ số Atwater), Protein 1003, Total lipid 1004, Carbohydrate 1005.
3. Quy trình trong notebook
Ghép dữ liệu: pivot_table đổi food_nutrient từ dạng dài sang rộng, rồi merge theo fdc_id và food_category_id (không dùng concat vì chỉ xếp chồng bảng, không nối theo khóa).
Quan sát dữ liệu thô: kích thước, kiểu dữ liệu, giá trị thiếu, trùng lặp, số món theo nhóm.
Làm sạch: xử lý thiếu (protein/fat/carbs thiếu điền 0 vì USDA không ghi khi không đáng kể; kcal thiếu ước lượng bằng 4P + 9F + 4C), gộp tên trùng, kiểm tra giá trị bất thường, phát hiện ngoại lệ theo IQR (giữ lại vì là món có thật như dầu, hạt).
Xuất file: lưu foods_clean.csv để nạp vào web.
4. Web 3D
Cách dùng
Mở file HTML bằng trình duyệt hỗ trợ WebGL và có Internet (thư viện Three.js, Chart.js, Tailwind và font tải qua CDN).
Xem video intro, điền tên và giới tính nhân vật, đọc mục đích và khuyến cáo sức khỏe, rồi bấm Bắt đầu vào NutriWorld.
Bấm Nạp dữ liệu và chọn foods_clean.csv (hoặc .json) để dùng đủ 380 món. Nếu không nạp, web dùng bộ 32 món mẫu có sẵn.
Kéo chuột để xoay, cuộn để phóng to, bấm dấu (+) hoặc phím điều khiển để đưa nhân vật tới từng phòng. Có nhạc nền, có thể bật hoặc tắt.
8 phòng chức năng
Tầng	Phòng	Chức năng
1	Lobby	"Tổng quan số món, đi nhanh tới mọi khu vực"
1	Food Explorer	"Tìm kiếm, lọc theo nhóm, giới hạn calo và protein"
1	Food Comparison	So sánh trực tiếp 2 thực phẩm bằng biểu đồ
1	Nutrition Analytics	Biểu đồ tương quan và năng lượng trung bình theo nhóm
2	Data Lab	"Tiền xử lý, thống kê, phân bố, theo nhóm, tương quan, hồi quy"
2	Daily Tracker	"Ghi khẩu phần trong ngày, thanh mục tiêu calo"
2	Meal Planner	"Gợi ý 3 món, khẩu phần co giãn theo ngân sách calo"
2	Calorie Room	Quy đổi calo và macro theo số gam


Data Lab: 6 thẻ
Tiền xử lý: dữ liệu thiếu, điền bằng Mean/Median/Mode (mô phỏng ẩn mỗi dòng thứ 10 rồi so sai số), dữ liệu trùng, ngoại lệ IQR, chuẩn hóa Min-Max và Z-score.
Thống kê: Mean, Median, Mode, Var, Std, Min, Q1, Q3, Max (phương sai mẫu chia n − 1, giống pandas).
Phân bố, Theo nhóm: histogram và so sánh theo nhóm thực phẩm.
Tương quan: ma trận Pearson r dạng heatmap.
Hồi quy: mô hình kcal = b0 + b1·Protein + b2·Fat + b3·Carbs, chia train/test (20%, 25% hoặc 30%, có seed, có nút chia lại), báo cáo MAE, MSE, RMSE, R² và biểu đồ thực tế so với dự đoán. Hệ số lý thuyết Atwater là 4, 9, 4 kcal/g nên b1, b2, b3 thường gần các số này.
5. Kết quả chính
Điền số liệu thật từ notebook và từ thẻ Hồi quy của Data Lab.
Số món sau làm sạch: 380 món thuộc [M] nhóm.
Tương quan: năng lượng với chất béo r = […], với protein r = […], với carbs r = […].
Hồi quy (seed 42, test 20%): b1 = […], b2 = […], b3 = […]; R² test = […], RMSE test = […] kcal.
Nhận xét: [viết 2-3 câu diễn giải, ví dụ hệ số gần 4, 9, 4 và R² cao vì năng lượng được tính từ chính ba chất này].
6. Cấu trúc thư mục
.
├── BTL_Thực_Phẩm_Và_Dinh_Dưỡng.ipynb   # Notebook ghép và làm sạch dữ liệu
├── foods_clean.csv                      # 380 món đã làm sạch
├── cuối_cuối_cùng.html                  # Web 3D (đã nhúng sẵn video và nhạc intro)
└── README.md
File CSV gốc của USDA không đính kèm vì dung lượng lớn, hãy tải từ liên kết ở mục 2.
7. Cách chạy notebook
Tải 4 file CSV của USDA và đặt vào Google Drive (/content/drive/MyDrive/).
Mở notebook trên Google Colab, chạy lần lượt từ trên xuống.
Thư viện: pandas, numpy, matplotlib, seaborn, scipy.
pip install pandas numpy matplotlib seaborn scipy
8. Hạn chế
Chỉ khoảng 380 món Foundation Foods, một số nhóm có rất ít món nên thống kê theo nhóm kém tin cậy.
Dữ liệu là giá trị trên 100 g, không có thông tin cách chế biến hay khẩu phần thực tế.
energy_kcal gần như là tổ hợp tuyến tính của protein, fat, carbs, nên hồi quy cho R² rất cao là điều dễ hiểu, không phải phát hiện mới.
Tương quan không có nghĩa là quan hệ nhân quả.
Daily Tracker không lưu khi tải lại trang.
Web cần Internet để tải thư viện; file HTML nặng (khoảng 17 MB) vì nhúng sẵn video và nhạc.
Chỉ mang tính tham khảo học thuật, không thay thế tư vấn y khoa hoặc dinh dưỡng cá nhân.
9. Thành viên thực hiện
Họ tên	           MSSV	    Phân công
Nguyễn Khánh Linh	 a54439	  làm hết 


Giảng viên hướng dẫn: Ngô Mạnh Cường 
10. Nguồn tham khảo
U.S. Department of Agriculture, Agricultural Research Service. FoodData Central. https://fdc.nal.usda.gov
