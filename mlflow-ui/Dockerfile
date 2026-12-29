```dockerfile
FROM python:3.11-slim
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
ENV MLFLOW_BACKEND_STORE_URI=sqlite:////app/mlflow.db
ENV MLFLOW_DEFAULT_ARTIFACT_ROOT=/app/artifacts
RUN pip install --no-cache-dir mlflow==3.19.0
RUN mkdir -p /app/artifacts
EXPOSE 10000
CMD ["sh", "-c", "mlflow db upgrade sqlite:////app/mlflow.db && exec mlflow server --backend-store-uri sqlite:////app/mlflow.db --default-artifact-root /app/artifacts --host 0.0.0.0 --port ${PORT:-10000} --workers 1 --allowed-hosts ticketrouter-mlflow-ah0z.onrender.com"]
```
