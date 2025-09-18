ARG REGISTRY_MIRROR=""

FROM ${REGISTRY_MIRROR}aquasec/trivy:0.66.0 AS trivy
FROM gcr.io/go-containerregistry/crane/debug@sha256:94f61956845714bea3b788445454ae4827f49a90dcd9dac28255c4cccb6220ad AS crane
FROM ghcr.io/awesome-containers/static-git:2.40.1 AS git
FROM quay.io/buildah/stable:v1.41.4

COPY --from=trivy /usr/local/bin/trivy /usr/local/bin
COPY --from=crane /ko-app/crane /usr/local/bin
COPY --from=git /bin/git /usr/local/bin

RUN touch /etc/subgid /etc/subuid \
&& chmod g=u /etc/subgid /etc/subuid /etc/passwd \
&& echo build:10000:65536 > /etc/subuid \
&& echo build:10000:65536 > /etc/subgid

# Use chroot because the default runc does not work when running rootless
RUN echo "export BUILDAH_ISOLATION=chroot" >> /home/build/.bashrc

# Use VFS because fuse does not work
RUN mkdir -p /home/build/.config/containers \
&& (echo '[storage]';echo 'driver = "vfs"') > /home/build/.config/containers/storage.conf

# The buildah container will run as `build` user
USER build
WORKDIR /home/build