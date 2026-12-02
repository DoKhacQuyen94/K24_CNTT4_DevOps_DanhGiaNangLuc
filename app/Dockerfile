FROM gradle:8.10.2-jdk17-alpine AS build
RUN mkdir -p /home/gradle/src
WORKDIR /home/gradle/src

COPY --chown=gradle:gradle build.gradle settings.gradle ./
RUN gradle dependencies --no-daemon || true

COPY --chown=gradle:gradle src ./src
RUN gradle bootJar --no-daemon

FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

RUN addgroup -S shop && adduser -S shop -G shop

COPY --from=build --chown=shop:shop /home/gradle/src/build/libs/shoplite.jar /app/shoplite.jar
ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

USER shop

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]