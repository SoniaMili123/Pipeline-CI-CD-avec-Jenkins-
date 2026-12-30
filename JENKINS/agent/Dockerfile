# Image de base : agent Jenkins avec Java 21
FROM jenkins/inbound-agent:jdk21

#passage  en administrateur pour installer les outils 
USER root

# Versions des outils
ARG MAVEN_VERSION=3.9.9
ARG DOCKER_VERSION=28.0.1

# Installation des utilitaires nécessaires
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        git \
        curl \
        ca-certificates \
        tar \
        gzip && \
    rm -rf /var/lib/apt/lists/*

    
# Installation de Maven
RUN curl -fSL --retry 5 --retry-all-errors --retry-delay 2 \
    https://repo.maven.apache.org/maven2/org/apache/maven/apache-maven/${MAVEN_VERSION}/apache-maven-${MAVEN_VERSION}-bin.tar.gz \
    -o /tmp/maven.tar.gz && \
    tar -xzf /tmp/maven.tar.gz -C /opt && \
    ln -s /opt/apache-maven-${MAVEN_VERSION} /opt/maven && \
    rm /tmp/maven.tar.gz

ENV MAVEN_HOME=/opt/maven
ENV PATH="${MAVEN_HOME}/bin:${PATH}"

# Installation du client Docker
RUN curl -fsSL \
    https://download.docker.com/linux/static/stable/x86_64/docker-${DOCKER_VERSION}.tgz \
    -o /tmp/docker.tgz && \
    tar -xzf /tmp/docker.tgz -C /tmp && \
    install /tmp/docker/docker /usr/local/bin/docker && \
    rm -rf /tmp/docker /tmp/docker.tgz

# Répertoire de travail de l'agent
WORKDIR /home/jenkins/agent

# Utilisation de root pour faciliter l'accès au socket Docker
USER root
