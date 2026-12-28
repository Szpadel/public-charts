FROM alpine:3.25.1@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e AS base_alpine

# languagetool.org publishes no release zip after 6.6. Newer releases are on Maven Central.
FROM maven:3.9.16-eclipse-temurin-17-alpine@sha256:b7c8d7298dbabbe750441736cd99a1d120a58083d5af8d2bd75a1624cfdd8f3a AS build-languagetool
WORKDIR /build
COPY pom.xml .
RUN mvn -B -ntp dependency:copy-dependencies -DincludeScope=runtime -DoutputDirectory=/app/libs

FROM base_alpine AS build-fasttext
ENV VERSION=0.9.2
RUN apk add --no-cache git make g++ linux-headers
WORKDIR /build
RUN git clone https://github.com/facebookresearch/fastText.git && cd fastText \
    # Fix compilation error in gcc >= 13
    && sed -i '13a #include <cstdint>' src/args.h
RUN cd fastText && make && mkdir /app && mv fasttext /app/fasttext

FROM base_alpine AS fasttext-model
RUN apk add --no-cache curl
WORKDIR /app
RUN curl -fL https://dl.fbaipublicfiles.com/fasttext/supervised-models/lid.176.bin -O

FROM base_alpine AS languagetool-server
# LanguageTool bundles a glibc build of Hunspell, which German needs.
RUN apk upgrade --no-cache && apk add --no-cache openjdk17-jre-headless tini libhunspell gcompat libstdc++
RUN addgroup -S languagetool && adduser -S languagetool -G languagetool
COPY --from=build-languagetool /app /app
COPY --from=build-fasttext /app/fasttext /app/fasttext
COPY --from=fasttext-model /app /app
WORKDIR /app
RUN echo "fasttextModel=/app/lid.176.bin" > server.properties \
    && echo "fasttextBinary=/app/fasttext" >> server.properties

EXPOSE 8081
USER languagetool
ENTRYPOINT ["/sbin/tini", "--"]
CMD ["java", "-cp", "libs/*", "org.languagetool.server.HTTPServer", \
    "--config", "server.properties", "--public", "--port", "8081", "--allow-origin"]
