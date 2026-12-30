# Market Risk: VaR, Expected Shortfall, Stress Testing và rủi ro thanh khoản cho danh mục đa tài sản

Dự án đo lường rủi ro thị trường của một danh mục 5 ETF, so sánh nhiều mô hình Value at Risk (VaR), kiểm định lại (backtest) các mô hình đó thử sức chịu đựng của danh mục qua các kịch bản khủng hoảng và đo rủi ro thanh khoản khi phải bán danh mục.

📓 Toàn bộ mã nguồn và kết quả: [`Market & Liquidity Risk Modeling.ipynb`](Market%20%26%20Liquidity%20Risk%20Modeling.ipynb)

## Tóm tắt kết quả

- **Rủi ro 1 ngày (lịch sử):** VaR 99% là **1,62%** (khoảng 162.000 USD trên danh mục 10 triệu USD), Expected Shortfall 99% là **2,29%** (khoảng 229.000 USD).
- **Đuôi dày:** excess kurtosis của lợi suất danh mục là **8,14**. Mô hình chuẩn (Gaussian) cho ES 99% chỉ 1,56%, thấp hơn khoảng một phần ba so với ES lịch sử.
- **Backtest:** trong 4 mô hình VaR 99%, chỉ **Historical VaR** qua được kiểm định Kupiec. **Không mô hình nào** qua được kiểm định độc lập và kiểm định bao phủ có điều kiện.
- **Stress test:** giai đoạn 2022 gây lỗ nặng nhất (**-24,81%**), do cổ phiếu và trái phiếu cùng giảm.
- **Thanh khoản:** danh mục 10 triệu USD bán hết trong 1 ngày, LVaR 99% khoảng **1,65%**. Với 10 tỷ USD, LVaR 99% là **2,56%** và cần 10 ngày; ở kịch bản cực đoan là **8,31%** và 34 ngày.

## 1. Dữ liệu và danh mục

| Mã | Loại tài sản | Tỷ trọng |
|---|---|---|
| SPY | Cổ phiếu Mỹ vốn hóa lớn (S&P 500) | 20% |
| QQQ | Cổ phiếu công nghệ / tăng trưởng (Nasdaq-100) | 20% |
| TLT | Trái phiếu kho bạc Mỹ dài hạn | 20% |
| LQD | Trái phiếu doanh nghiệp hạng đầu tư | 20% |
| GLD | Vàng | 20% |

- Nguồn: Yahoo Finance (qua `yfinance`), giá đã điều chỉnh.
- Giai đoạn: 04/01/2010 đến 24/12/2026, gồm 4.271 phiên giá và 4.270 quan sát lợi suất.
- Lợi suất logarit theo ngày: $r_t = \ln(P_t / P_{t-1})$.
- Lợi suất danh mục được tính bằng tổng có trọng số của các lợi suất logarit (xấp xỉ cho danh mục tái cân bằng hằng ngày).
- Giá trị danh mục giả định: 10.000.000 USD.

## 2. Đặc điểm của danh mục

| Chỉ số | Giá trị |
|---|---|
| Lợi suất logarit trung bình (năm hóa) | 8,40% |
| Độ biến động (năm hóa) | 9,46% |
| Skewness | -0,29 |
| Excess kurtosis | 8,14 |
| Ngày tệ nhất / tốt nhất | -5,60% / +5,44% |
| Mức sụt giảm tối đa (max drawdown) | -25,53% (đáy ngày 20/10/2022) |

### Tương quan

![Ma trận tương quan](correlation_matrix.png)

- SPY và QQQ tương quan **0,93**, nên 40% vốn cổ phiếu gần như cùng chịu một nguồn rủi ro.
- TLT tương quan âm với SPY (-0,28) và QQQ (-0,22), có tác dụng phòng hộ tính trung bình trên toàn giai đoạn.
- LQD và TLT tương quan 0,69.
- GLD tương quan thấp với cổ phiếu (dưới 0,10).

Đây là tương quan trung bình của cả giai đoạn. Kết quả stress test năm 2022 cho thấy tác dụng đa dạng hóa có thể biến mất.

### Biến động và sụt giảm

![Độ biến động trượt 60 ngày](rolling_volatility.png)

![Sụt giảm của danh mục](drawdown.png)

Độ biến động không ổn định theo thời gian và tập trung thành cụm, cao nhất vào năm 2020. Đây là lý do cần thử các mô hình có biến động thay đổi theo thời gian.

## 3. VaR và Expected Shortfall

Ba phương pháp, tính trên toàn bộ mẫu, kỳ hạn 1 ngày:

- **Historical:** dùng phân vị thực nghiệm của lợi suất.
- **Gaussian:** giả định lợi suất phân phối chuẩn.
- **Monte Carlo:** 100.000 mô phỏng từ phân phối chuẩn nhiều chiều (seed 42).

| Phương pháp | VaR 95% | ES 95% | VaR 99% | ES 99% |
|---|---|---|---|---|
| Historical | 0,93% | 1,41% | 1,62% | 2,29% |
| Gaussian | 0,95% | 1,20% | 1,35% | 1,56% |
| Monte Carlo | 0,95% | 1,20% | 1,36% | 1,56% |

![Phân phối lợi suất và VaR lịch sử](return_distribution.png)

- Ở mức 95%, VaR của ba phương pháp gần nhau, nhưng ES Gaussian đã thấp hơn ES lịch sử.
- Ở mức 99%, mô hình chuẩn đánh giá thấp rõ rệt rủi ro đuôi.
- Monte Carlo cho kết quả gần trùng Gaussian vì dùng cùng giả định phân phối chuẩn. Nó không phải là bằng chứng độc lập xác nhận mô hình Gaussian.

## 4. Backtest VaR 99%

### Thiết kế

| Mô hình | Cách ước lượng |
|---|---|
| Historical VaR | Phân vị 1% trên cửa sổ trượt 500 ngày |
| Rolling Gaussian VaR | Trung bình và độ lệch chuẩn trên cửa sổ trượt 500 ngày |
| EWMA Gaussian VaR | Phương sai EWMA với λ = 0,94, trung bình bằng 0, phân vị chuẩn |
| Student-t EWMA VaR | Biến động EWMA, phân vị Student-t khớp trên 500 phần dư chuẩn hóa trước đó |

Mỗi dự báo chỉ dùng dữ liệu đến ngày liền trước, tránh nhìn trước tương lai (look-ahead bias). Một "vi phạm" là ngày lợi suất thực tế thấp hơn -VaR. Tỷ lệ vi phạm kỳ vọng là 1%.

Ba kiểm định được dùng:

- **Kupiec:** tỷ lệ vi phạm có đúng 1% không.
- **Christoffersen:** các vi phạm có độc lập với nhau không (so ngày này với ngày liền trước).
- **Bao phủ có điều kiện:** kết hợp hai kiểm định trên.

### Kết quả

| Mô hình | Số ngày | Vi phạm | Tỷ lệ | p (Kupiec) | p (Độc lập) | p (Có điều kiện) |
|---|---|---|---|---|---|---|
| Historical | 3.770 | 42 | 1,11% | **0,489** ✅ | 0,0011 ❌ | 0,0037 ❌ |
| Rolling Gaussian | 3.770 | 66 | 1,75% | <0,0001 ❌ | <0,0001 ❌ | <0,0001 ❌ |
| EWMA Gaussian | 3.770 | 79 | 2,10% | <0,0001 ❌ | 0,0014 ❌ | <0,0001 ❌ |
| Student-t EWMA | 3.270 | 46 | 1,41% | 0,028 ❌ | 0,0004 ❌ | 0,0002 ❌ |

✅ không bác bỏ ở mức ý nghĩa 5%, ❌ bác bỏ.

**Lưu ý khi so sánh:** Student-t cần thêm 500 ngày khởi tạo nên được đánh giá trên mẫu ngắn hơn. Ước tính từ bảng vi phạm theo năm (bỏ giai đoạn đến hết 2013), trên gần cùng giai đoạn thì Historical có khoảng 38 vi phạm (1,16%) và Rolling Gaussian khoảng 61 vi phạm (1,87%). Như vậy Historical vẫn gần mức 1% hơn Student-t (1,41%).

![Backtest VaR 99%](var_backtest.png)

### Vi phạm xảy ra theo cụm

![Số vi phạm theo năm](exceptions_by_year.png)

Vi phạm tập trung vào các năm 2015, 2018, 2020, 2022, 2025 và 2026. Sau một ngày vi phạm, xác suất vi phạm tiếp ngay hôm sau cao hơn nhiều lần:

| Mô hình | Sau ngày không vi phạm | Sau ngày vi phạm |
|---|---|---|
| Historical | 1,02% | 9,52% |
| Rolling Gaussian | 1,57% | 12,12% |
| EWMA Gaussian | 1,95% | 8,86% |
| Student-t EWMA | 1,27% | 10,87% |

### EWMA phản ứng nhanh nhưng chưa đủ

![EWMA và Rolling Gaussian](ewma_vs_gaussian.png)

EWMA điều chỉnh theo biến động nhanh hơn cửa sổ 500 ngày, nhưng khi đi cùng phân phối chuẩn lại có nhiều vi phạm nhất. Phần dư sau khi chuẩn hóa bằng EWMA vẫn có đuôi dày (excess kurtosis 2,91). Khớp Student-t trên toàn mẫu phần dư cho khoảng 6,12 bậc tự do, phân vị 1% là -2,70 so với -2,33 của phân phối chuẩn.

![Bậc tự do Student-t theo thời gian](student_t_df.png)

Dùng Student-t giúp tỷ lệ vi phạm giảm về 1,41%. Bậc tự do ước lượng dao động từ khoảng 3,9 đến 17,5, tức độ dày của đuôi thay đổi theo thời gian.

## 5. Stress testing

### Kịch bản lịch sử

Mua và nắm giữ từ đầu kịch bản, không tái cân bằng.

| Kịch bản | Giai đoạn | SPY | QQQ | TLT | LQD | GLD | Danh mục | Lỗ (USD) |
|---|---|---|---|---|---|---|---|---|
| Bán tháo Q4/2018 | 01/10 – 24/12/2018 | -18,9% | -22,5% | +4,4% | -1,3% | +6,4% | -6,37% | 636.950 |
| Sụp đổ COVID-19 | 19/02 – 23/03/2020 | -33,4% | -27,2% | +14,2% | -12,4% | -3,1% | -12,37% | 1.237.452 |
| Bán tháo 2022 | 03/01 – 20/10/2022 | -22,2% | -32,0% | -34,9% | -23,5% | -11,4% | -24,81% | 2.480.675 |

Ngày kết thúc kịch bản 2022 trùng với đáy drawdown của danh mục, được chọn sau khi đã biết kết quả.

### Kịch bản giả định

| Kịch bản | SPY | QQQ | TLT | LQD | GLD | Danh mục | Lỗ (USD) |
|---|---|---|---|---|---|---|---|
| Equity Crash | -25% | -30% | +8% | -5% | +5% | -9,40% | 940.000 |
| Rates Shock | -10% | -15% | -20% | -12% | -5% | -12,40% | 1.240.000 |
| Risk-Off Crisis | -30% | -35% | +10% | -10% | +10% | -11,00% | 1.100.000 |
| Cross-Asset Selloff | -30% | -35% | -25% | -15% | -10% | -23,00% | 2.300.000 |

![Hiệu suất danh mục trong các kịch bản](stress_scenarios.png)

![Đóng góp lãi lỗ theo tài sản](stress_contributions.png)

Cổ phiếu là nguồn lỗ lớn nhất ở 3 trong 4 kịch bản giả định. Riêng Rates Shock, trái phiếu (TLT và LQD, -640.000 USD) lỗ nhiều hơn cổ phiếu (-500.000 USD). Trường hợp xấu nhất xảy ra khi trái phiếu và vàng không còn bù đắp cho cổ phiếu.

## 6. Rủi ro thanh khoản

### Phương pháp và giả định

- **Amihud (cửa sổ 63 ngày):** |lợi suất| trên mỗi 1 tỷ USD giao dịch, càng cao càng kém thanh khoản.
- **Corwin–Schultz (trung bình 21 ngày):** ước lượng chênh lệch mua bán từ giá cao và thấp. Đây là biến đại diện, không phải spread niêm yết.
- **Spread trong điều kiện thường (giả định):** SPY, QQQ 0,5 bps; GLD 1 bps; TLT, LQD 1,5 bps.
- **Thanh lý:** bán tối đa 10% khối lượng mỗi ngày (thử thêm 5% và 20%), tác động giá theo luật căn bậc hai với hệ số 1,0.
- **LVaR:** VaR 99% lịch sử, cộng phần rủi ro do thời gian nắm giữ kéo dài, chi phí spread và tác động giá.

### LVaR theo spread (VaR cộng nửa spread)

| Độ tin cậy | VaR | LVaR (spread giả định) | LVaR (spread căng thẳng, phân vị 99% của Corwin–Schultz) |
|---|---|---|---|
| 95% | 0,93% | 0,93% | 1,27% |
| 99% | 1,62% | 1,63% | 1,96% |

### Theo quy mô danh mục

Dùng khối lượng trung vị của 252 phiên gần nhất. Trạng thái căng thẳng: khối lượng thấp, biến động cao và spread rộng theo phân vị lịch sử.

| Danh mục | Số ngày (thường / căng thẳng) | LVaR 99% thường | LVaR 99% căng thẳng |
|---|---|---|---|
| 10 triệu USD | 1 / 1 | 1,65% | 3,06% |
| 100 triệu USD | 1 / 1 | 1,69% | 3,12% |
| 1 tỷ USD | 1 / 1 | 1,81% | 3,33% |
| 10 tỷ USD | 8 / 10 | 2,41% | 4,56% |

### Thanh khoản trong các đợt khủng hoảng

So với 252 phiên trước mỗi đợt, spread ước lượng trong giai đoạn COVID-19 tăng mạnh: SPY 10,4 lần, LQD 8,3 lần, QQQ 8,0 lần, TLT 5,0 lần, GLD 1,9 lần. Khối lượng giao dịch theo USD cũng tăng 2,6 đến 3,6 lần, nên khối lượng lớn không đồng nghĩa với chi phí thấp.

### Mô phỏng thanh lý

Phát lại khối lượng thực tế của 252 phiên gần nhất theo đúng thứ tự, bắt đầu từ 24/12/2025.

| Danh mục | Số ngày (5% / 10% / 20%) | Chi phí ở mức 10% |
|---|---|---|
| 10 triệu USD | 1 / 1 / 1 | 3,0 bps |
| 100 triệu USD | 1 / 1 / 1 | 8,4 bps |
| 1 tỷ USD | 4 / 3 / 2 | 23,5 bps |
| 10 tỷ USD | 16 / 10 / 6 | 32,1 bps |

![Mô phỏng thanh lý](liquidation_simulation.png)

Số ngày ở đây có thể khác bảng theo quy mô vì dùng khối lượng từng ngày thay cho trung vị. Mô phỏng bắt đầu đúng phiên trước Giáng sinh, khi khối lượng rất thấp, nên kết quả nhạy với ngày bắt đầu.

### Stress thanh khoản giả định (10 tỷ USD)

| Kịch bản | Khối lượng | Spread | Biến động | Số ngày | LVaR 99% |
|---|---|---|---|---|---|
| Normal | ×1,0 | ×1,0 | ×1,00 | 10 | 2,56% |
| Moderate | ×0,7 | ×1,5 | ×1,25 | 13 | 3,50% |
| Severe | ×0,4 | ×2,5 | ×1,50 | 18 | 4,97% |
| Extreme | ×0,2 | ×4,0 | ×2,00 | 34 | 8,31% |

![Stress thanh khoản](liquidity_stress.png)

### Tài sản nào đáng chú ý

- SPY thanh khoản sâu nhất (khoảng 43 tỷ USD/ngày), TLT mỏng nhất theo giá trị giao dịch (khoảng 2,9 tỷ USD/ngày).
- Theo Amihud, GLD kém thanh khoản nhất.
- Với 10 tỷ USD, TLT đóng góp nhiều nhất vào rủi ro thanh khoản (47%), tiếp theo là GLD (37%) và LQD (27%). QQQ và SPY đóng góp âm do cách phân bổ Euler.

![Bảng tổng hợp thanh khoản](liquidity_dashboard.png)

## 7. Kết luận

1. Giả định phân phối chuẩn đánh giá thấp rủi ro đuôi của danh mục này.
2. Historical VaR có tỷ lệ vi phạm gần 1% nhất, nhưng vi phạm vẫn theo cụm nên chưa đạt yêu cầu về bao phủ có điều kiện.
3. EWMA xử lý biến động thay đổi, Student-t bổ sung đuôi dày; mô hình kết hợp cải thiện rõ so với EWMA Gaussian nhưng vẫn bị bác bỏ.
4. Chỉ nhìn VaR 1 ngày là không đủ: các đợt giảm kéo dài như 2022 gây lỗ lớn hơn nhiều lần, nên cần đi kèm stress test.
5. Rủi ro thanh khoản nhỏ với danh mục 10 triệu USD (khoảng 1,8% LVaR) nhưng đáng kể khi quy mô lên tới hàng tỷ USD.

## 8. Hạn chế

- Lợi suất danh mục tính từ tổng có trọng số của lợi suất logarit là xấp xỉ. Số tiền VaR/ES được tính bằng cách nhân trực tiếp tỷ lệ này với giá trị danh mục.
- Chưa tính chi phí giao dịch của việc tái cân bằng.
- Spread niêm yết, tỷ lệ tham gia và hệ số tác động giá là giả định, chưa hiệu chỉnh bằng dữ liệu giao dịch.
- Corwin–Schultz cho spread cao hơn nhiều so với mức giả định (ví dụ GLD khoảng 34 bps so với 1 bps).
- Khối lượng ETF trên sàn chưa phản ánh thanh khoản từ cơ chế tạo lập và hoàn đổi chứng chỉ quỹ.
- Kết quả mô phỏng thanh lý phụ thuộc ngày bắt đầu.
- VaR/ES ở mục 3 là ước lượng trong mẫu trên toàn giai đoạn.
- Mới backtest VaR ở mức 99%, chưa backtest Expected Shortfall.
- Số cặp vi phạm liên tiếp rất ít (4 đến 8), nên p-value của kiểm định độc lập chỉ nên xem là gần đúng.
- Kịch bản giả định do người phân tích đặt ra, không gắn với xác suất.
- Dữ liệu tải trực tiếp từ Yahoo Finance, giá điều chỉnh có thể thay đổi nhẹ giữa các lần chạy.

## 9. Hướng phát triển

- Thử GARCH / GJR-GARCH thay cho EWMA với λ cố định.
- Thử Filtered Historical Simulation hoặc Extreme Value Theory cho phần đuôi.
- Backtest Expected Shortfall (ví dụ kiểm định Acerbi–Szekely).
- Phân rã VaR theo từng tài sản (component VaR).

## Cách chạy lại

```bash
pip install numpy pandas matplotlib yfinance scipy jupyter
jupyter notebook "Market & Liquidity Risk Modeling.ipynb"
```
