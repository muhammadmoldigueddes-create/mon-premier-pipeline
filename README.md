# Mon Premier Pipeline

A learning project demonstrating **CI/CD pipelines** with Docker and GitHub Actions. This repository showcases automated testing, building, and deployment workflows.

## Project Overview

This project is a simple web application deployed via multiple CI/CD workflows to practice:

- **Docker** containerization
- **GitHub Actions** for continuous integration and deployment
- **Automated testing** workflows
- **Image building and deployment** to Docker Hub or container registries

## Application

The project serves a simple HTML page that displays:

```
"Déployé automatiquement avec GitHub Actions !"
(Automatically deployed with GitHub Actions!)
```

## CI/CD Workflows

The `.github/workflows/` directory contains multiple pipeline definitions:

- **ci.yml** – Continuous Integration (testing and validation)
- **cd.yml** – Continuous Deployment (automated deployment)
- **docker-ci.yml** – Docker build workflow
- **docker-cd.yml** – Docker image deployment

## Docker

### Build the Image

```bash
docker build -t mon-premier-pipeline .
```

### Run the Container

```bash
docker run --rm -p 8080:80 mon-premier-pipeline
```

Visit `http://localhost:8080` to see the application.

### Image Details

The Docker image is based on `nginx:alpine` and serves static files from `/usr/share/nginx/html`.

## Local Development

1. **Clone the repository:**
   ```bash
   git clone https://github.com/muhammadmoldigueddes-create/mon-premier-pipeline.git
   cd mon-premier-pipeline
   ```

2. **View the HTML locally:**
   ```bash
   open index.html
   ```

## Learning Outcomes

This project demonstrates:

- ✅ Docker containerization basics
- ✅ GitHub Actions workflow syntax
- ✅ Automated CI/CD pipelines
- ✅ Container image building and deployment
- ✅ Infrastructure automation

## Technologies

- **Docker** – Container platform
- **GitHub Actions** – CI/CD automation
- **Nginx** – Web server
- **HTML5** – Static content

## Next Steps

To extend this project:

- Add unit tests in the CI workflow
- Push images to Docker Hub or ghcr.io
- Implement automated deployment to cloud platforms
- Add health checks and monitoring

## License

MIT License – see [LICENSE](LICENSE) if present, or use MIT by default.
