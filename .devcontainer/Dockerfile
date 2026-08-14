FROM mcr.microsoft.com/devcontainers/base:ubuntu-22.04

# 1. Instala dependências básicas do sistema
RUN apt-get update && apt-get install -y \
    curl \
    wget \
    gnupg \
    python3-pip \
    redis-tools \
    openjdk-17-jre-headless \
    && apt-get clean -y && rm -rf /var/lib/apt/lists/*

# 2. Instala o mongosh com resiliência de rede
RUN curl --retry 3 -fsSL https://downloads.mongodb.com/compass/mongodb-mongosh_2.9.2_amd64.deb -o mongosh.deb \
    && dpkg -i mongosh.deb \
    && rm mongosh.deb

# 3. Instala o cqlsh (Cassandra)
RUN pip3 install cqlsh

# 4. Instala o cypher-shell
RUN curl -fsSL https://debian.neo4j.com/neotechnology.gpg.key | gpg --dearmor -o /usr/share/keyrings/neo4j.gpg \
    && echo "deb [signed-by=/usr/share/keyrings/neo4j.gpg] https://debian.neo4j.com stable 5" | tee /etc/apt/sources.list.d/neo4j.list \
    && apt-get update \
    && apt-get install -y cypher-shell \
    && apt-get clean -y && rm -rf /var/lib/apt/lists/*
