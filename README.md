\# 선형회귀분석을 이용한 게임 플레이타임 예측



Steam 게임 데이터로 가격 · 긍정리뷰 · 업적수를 보고 평균 플레이시간(분)을 예측합니다.



\## 데이터

\- Steam Games Dataset 2025 (Kaggle)

\- https://www.kaggle.com/datasets/artermiloff/steam-games-dataset

\- 사용 파일: games\_march2025\_cleaned.csv (약 469MB, 용량 문제로 저장소에 올리지 않음)



\## 결과

\- R² 0.22, MAE 182.3분

\- 플레이시간 = 6.82×가격 + 0.0053×긍정리뷰 − 0.0098×업적수 + 168.07

