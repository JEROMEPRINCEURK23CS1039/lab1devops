# Flask App Containerization and Docker Hub Deployment

This folder contains a minimal Flask app and Dockerfile demonstrating containerization.

Files:
- `app.py` - simple Flask app
- `requirements.txt` - Python dependencies
- `Dockerfile` - builds image exposing port 5000

Build locally:

```bash
# from workspace root
cd exp2
docker build -t flask-docker-app .
```

Run:

```bash
docker run -p 5000:5000 flask-docker-app
# visit http://localhost:5000
```

Push to Docker Hub (replace <user>):

```bash
docker tag flask-docker-app <user>/flask-docker-app:latest
docker push <user>/flask-docker-app:latest
```
