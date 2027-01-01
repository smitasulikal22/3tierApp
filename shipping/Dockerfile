#
# Build
#
FROM maven:3.9-eclipse-temurin-8 AS build

#RUN apt-get update && \
#    apt-get install -y --no-install-recommends \
#        ca-certificates-java \
#        maven && \
#    apt-get clean && \
#    rm -rf /var/lib/apt/lists/* && \
#    update-ca-certificates -f

WORKDIR /opt/shipping

COPY pom.xml /opt/shipping/

#RUN mvn dependency:resolve
RUN mvn -B dependency:resolve

COPY src /opt/shipping/src/

#RUN mvn package
RUN mvn -B clean package

#
# Run
#
#FROM openjdk:8-jdk

FROM eclipse-temurin:8-jdk-jammy

EXPOSE 8080

WORKDIR /opt/shipping

ENV CART_ENDPOINT=cart:8080
ENV DB_HOST=mysql

COPY --from=build /opt/shipping/target/shipping-1.0.jar shipping.jar

CMD [ "java", "-Xmn256m", "-Xmx768m", "-jar", "shipping.jar" ]

