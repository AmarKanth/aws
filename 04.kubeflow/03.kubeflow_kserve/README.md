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

+ Install kserve
```
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/latest/download/cert-manager.yaml

kubectl create namespace kserve
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

helm install kserve-crd oci://ghcr.io/kserve/charts/kserve-crd \
  --version v0.16.0 \
  -n kserve \
  --wait

helm install kserve oci://ghcr.io/kserve/charts/kserve \
  --version v0.16.0 \
  -n kserve \
  --set kserve.controller.deploymentMode=RawDeployment \
  --wait

kubectl get crds
kubectl get pods -n kserve
```

+ Setup kserve
```
In serviceaccount.ymal provide AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY

kubectl apply -f k8s/serviceaccount.yaml
kubectl apply -f k8s/inference.yaml

kubectl get inferenceservice -n churn-model
kubectl get inferenceservice churn-predictor -n churn-model -w

aws s3 cp models/churn_model.pkl s3://ml-cicd-amar/models/churn_model.pkl
kubectl port-forward svc/churn-predictor-predictor 6009:80 --address 0.0.0.0 -n churn-model

curl -X POST http://localhost:6009/v1/models/churn-predictor:predict \
  -H "Content-Type: application/json" \
  -d '{
    "instances": [
      [45, 24, 79.99, 1920.00, 3]
    ]
  }'
```
