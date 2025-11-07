# Deployment Precautions & Checklist

1. **Secrets**: Never store API keys or database credentials in the repository. Use Streamlit Cloud secrets or environment variables.
2. **requirements.txt**: Pin versions if stability is required (e.g., xgboost==1.8.1).
3. **Large files**: Do not commit large datasets or model binaries. Use external storage (S3, GCS) or Git LFS.
4. **MLflow**: For production, configure a remote MLflow Tracking server (not local file system).
5. **Logging & Monitoring**: Add logging and health endpoints for the app.
6. **Privacy & Compliance**: Anonymize PII and follow data regulations.
7. **Resource Limits**: Streamlit Cloud has memory/CPU limits. Test performance with representative load.
8. **CI/CD**: Use GitHub Actions to run tests and lint on PRs before deploying.
