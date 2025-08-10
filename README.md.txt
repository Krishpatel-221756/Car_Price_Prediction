?? Car Price Prediction
This project predicts the selling price of cars using machine learning. It uses the provided dataset 
(car_data.csv) and compares the performance of two different models:
*	Linear Regression
*	Random Forest Regressor
The goal is to demonstrate model building, evaluation, and comparison in a clean, reproducible way.
 
?? Dataset Overview
The dataset contains information about used cars, including:
*	Car_Name — Name of the car
*	Year — Year of manufacture
*	Selling_Price — Price at which the car is being sold
*	Present_Price — Current showroom price
*	Kms_Driven — Kilometers driven
*	Fuel_Type — Fuel type (Petrol/Diesel/CNG)
*	Seller_Type — Seller type (Dealer/Individual)
*	Transmission — Manual or Automatic
*	Owner — Number of previous owners
 
?? Installation & Setup
1.	Clone the repository
git clone https://github.com/your-username/Car-Price-Prediction.git
cd Car-Price-Prediction
2.	Create a virtual environment (recommended)
python -m venv venv
source venv/bin/activate    # On Mac/Linux
venv\Scripts\activate       # On Windows
3.	Install dependencies
pip install -r requirements.txt
4.	Run the project
python src/car_price_prediction.py
 
?? Models Compared
*	Linear Regression — Simple and interpretable
*	Random Forest Regressor — More complex, handles non-linear data better
 
?? Results
Model
R² Score
Linear Regression
0.XX
Random Forest Regressor
0.XX
(Replace 0.XX with your actual results after training.)
 
?? License
This project is licensed under the MIT License.

