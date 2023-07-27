FROM aquasec/trivy:0.43.1 as trivy
FROM gcr.io/go-containerregistry/crane/debug:v0.15.2 as crane
FROM gcr.io/kaniko-project/executor:v1.9.1-debug

COPY --from=trivy /usr/local/bin/trivy /kaniko
COPY --from=crane /ko-app/crane /kaniko
