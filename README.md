# Do An Mon Hoc Phan Tich Du Lieu

## Tong quan
Day la do an mon hoc Phan tich du lieu, tap trung phan tich hanh vi tieu dung trong linh vuc thuong mai dien tu (E-commerce), ket hop EDA va thu nghiem mo hinh hoc may.

## Muc tieu
- Kham pha va hieu cac yeu to anh huong den hanh vi mua sam.
- Phan tich moi lien he giua do tuoi, thu nhap, kenh mua sam, giam gia va y dinh mua hang.
- Thu nghiem mo hinh du doan voi ANN va XGBoost.
- Trinh bay ket qua duoi dang notebook truc quan, de theo doi.

## Du lieu su dung
- Tep du lieu: `Data/Ecommerce_Consumer_Behavior_Analysis_Data.csv`
- Du lieu gom cac thuoc tinh nhan khau hoc, hanh vi mua sam, muc do anh huong mang xa hoi, nhay cam giam gia, muc do trung thanh thuong hieu, va y dinh mua hang.

## Cau truc du an
```
Phantichdulieudoan/
|-- Code/
|   |-- ANN_XGboost_model.ipynb
|   |-- CustomerBehavior_EDA_AgeIncomeCategory.ipynb
|   |-- Discount_vs_Purchase_Amount.ipynb
|   |-- Ecommerce_Consumer_Behavior_EDA.ipynb
|   |-- Ecommerce_EDA_SocialInfluencel.ipynb
|   |-- Loyalty_Program_Impact.ipynb
|   |-- model_discount_used.ipynb
|   |-- Purchase_Category_Analysis.ipynb
|   `-- Purchase_Channel_Analysis.ipynb
|-- Data/
|   `-- Ecommerce_Consumer_Behavior_Analysis_Data.csv
`-- README.md
```

## Noi dung cac notebook
- `Ecommerce_Consumer_Behavior_EDA.ipynb`: Tong quan du lieu va cac thong ke co ban.
- `CustomerBehavior_EDA_AgeIncomeCategory.ipynb`: Phan tich hanh vi theo do tuoi va muc thu nhap.
- `Discount_vs_Purchase_Amount.ipynb`: Kiem tra tac dong cua giam gia den gia tri don hang.
- `Purchase_Category_Analysis.ipynb`: Phan tich danh muc san pham duoc mua.
- `Purchase_Channel_Analysis.ipynb`: So sanh hanh vi theo kenh mua sam.
- `Loyalty_Program_Impact.ipynb`: Danh gia anh huong cua chuong trinh khach hang than thiet.
- `Ecommerce_EDA_SocialInfluencel.ipynb`: Phan tich vai tro cua anh huong mang xa hoi.
- `model_discount_used.ipynb`: Thu nghiem mo hinh lien quan den bien giam gia su dung.
- `ANN_XGboost_model.ipynb`: Xay dung va so sanh mo hinh ANN, XGBoost.

## Huong dan su dung
1. Clone du an ve may:
   ```bash
   git clone <repo-url>
   ```
2. Cai dat thu vien can thiet:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter
   ```
3. Mo cac notebook trong thu muc `Code/` de chay tung phan tich.
4. Dam bao duong dan den file CSV trong thu muc `Data/` la dung.

## Cong cu va thu vien
- Python
- Jupyter Notebook
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- XGBoost

## Tac gia
- Ho ten: Nguyen Nuoc Khang
- Email: khangnguyen2x0@gmail.com

---