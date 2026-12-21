# Build from repository root: docker build -f test/fixtures/runtime/Dockerfile -t bitrix-runtime-fixture .
FROM quay.io/bitrix24/php:8.5.14-fpm-v1-alpine@sha256:9dc2bfe12cdead27d467a76b47638fbd059821794dd37d8cfb85397737b37baf
USER root
COPY test/fixtures/runtime/ /opt/www/
COPY internal/runtime/templates/bitrix/ /tmp/operator-templates/
COPY hack/runtime/prepare-release.sh /tmp/prepare-release.sh
RUN sh /tmp/prepare-release.sh /opt/www /tmp/operator-templates \
    && rm -rf /tmp/operator-templates /tmp/prepare-release.sh /opt/www/Dockerfile /opt/www/Dockerfile.dockerignore \
    && chmod -R a+rX /opt/www
LABEL team.m8.bitrix-operator.runtime-contract="v1"
USER 10001:10001
WORKDIR /opt/www
