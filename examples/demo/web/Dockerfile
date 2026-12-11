ARG BASE=python:3-alpine
FROM ${BASE}
WORKDIR /app
# root で動かさない (nobody。BASE を替えても名前に頼らないよう番号で)
USER 65534:65534
CMD ["python", "/app/app.py"]
