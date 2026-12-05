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

+ DVC Setup (Data Version Control)
```
dvc init
dvc remote add -d myremote s3://ml-cicd-amar
dvc add data/churn_data.csv
dvc add models/churn_model.pkl
dvc push

git add .
git commit -m "Track model and data files"
git push origin main
```

+ Create the cluster
```
minikube start --cpus=4 --memory=12288
```
