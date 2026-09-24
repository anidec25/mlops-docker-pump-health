# Pump health, in a container

Companion code for the session on containerization with Docker and Docker Hub.

A water utility logs five readings from each of its pumps once a day. A model
scores the latest readings for the chance that the pump fails within seven
days, and a small FastAPI service answers one question over HTTP: should a
crew inspect this pump first. The project is deliberately small, so that the
only new thing in the session is the container around it.

## Layout

```
train.py            generates the readings from a fixed seed, fits the model, writes model/
app/main.py         the service: GET /health, POST /predict
model/              model.joblib and meta.json, committed so the image can be built at once
requirements.txt    exact versions, the environment the image freezes
Dockerfile          how the image is built
.dockerignore       what the build never sees
```

## The container

```bash
docker build -t pump-health:0.1.0 .
docker run -d --name pump-api -p 9000:8000 pump-health:0.1.0
curl -s http://localhost:9000/health
```

```bash
curl -s -X POST http://localhost:9000/predict \
  -H 'content-type: application/json' \
  -d '{"bearing_temp_c": 81, "vibration_mm_s": 4.8, "discharge_pressure_bar": 7.9,
       "motor_current_a": 22, "hours_since_service": 3600}'
```

`-p 9000:8000` publishes the container's port 8000 on port 9000 of your
machine. The numbers differ on purpose, so that it is always clear which side
is which. <http://localhost:9000/docs> is the generated API page.

Nothing has to be installed on your machine except Docker. Python, the
libraries and the model are all inside the image.

## Retraining

The image carries `train.py`, so training can run in a container too, writing
its output to a folder mounted from your machine:

```bash
docker run --rm -v "$PWD/scratch/retrained:/out" pump-health:0.1.0 python train.py --out /out
```

`scratch/` is in `.gitignore`. The service reads its model from `MODEL_DIR`,
default `model/`, so a retrained model can be mounted over the baked one
without rebuilding.

## Without Docker

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --port 8000
```

Python 3.12. `scikit-learn` must be exactly 1.9.1, the version that pickled
`model.joblib`. `/health` reports `degraded` when it is not.
