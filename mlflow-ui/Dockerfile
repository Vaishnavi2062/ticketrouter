FROM python:3.11-slim
RUN pip install --no-cache-dir mlflow==3.19.0 gunicorn
RUN mkdir -p /app/artifacts
ENV MLFLOW_BACKEND_STORE_URI=sqlite:////app/mlflow.db
ENV MLFLOW_DEFAULT_ARTIFACT_ROOT=/app/artifacts
CMD ["sh", "-c", "mlflow db upgrade sqlite:////app/mlflow.db && exec mlflow server --host 0.0.0.0 --port ${PORT:-10000} --backend-store-uri sqlite:////app/mlflow.db --default-artifact-root /app/artifacts --allowed-hosts '*' --cors-allowed-origins '*'"]
