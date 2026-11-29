+ Generate Train data
```
mkdir data
python3 generate_data.py
```

+ Create Model
```
mkdir models
python3 train.py
```

+ Api Usage
```
python3 api.py

curl -X POST http://localhost:8000/predict \
  -H "Content-Type: application/json" \
  -d '{
    "age": 45,
    "tenure_months": 24,
    "monthly_charges": 79.99,
    "total_charges": 1920.00,
    "num_support_calls": 3
  }'
```
