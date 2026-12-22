# 第十五週｜傳統時間序列 vs. 遞迴神經網路：CO₂ 五年預測
- 姓名：曹閎勝　學號：412422024
- 資料：Mauna Loa CO₂ 月平均（statsmodels 內建），1958–2001；測試期為最後 60 個月

## 模型比較（測試期）

| 模型 | RMSE | MAE | MAPE | MASE |
|---|---|---|---|---|
| SARIMA(1,1,1)(0,1,1)12 | 0.945 | 0.850 | 0.231 | 0.678 |
| SARIMA (AIC best) | 0.945 | 0.850 | 0.231 | 0.678 |
| LSTM (recursive) | 1.731 | 1.558 | 0.423 | 1.244 |
| Drift | 3.208 | 2.698 | 0.731 | 2.154 |
| Seasonal naive | 5.727 | 5.159 | 1.399 | 4.119 |
| Naive | 6.188 | 5.504 | 1.491 | 4.394 |

![CO2](w15_fig1_co2.png)

![STL](w15_fig2_stl.png)

![SARIMA](w15_fig3_sarima.png)

![Compare](w15_fig4_compare.png)

## 我的觀察
（請把反思貼在這裡）