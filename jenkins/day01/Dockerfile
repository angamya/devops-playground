FROM jenkins/jenkins:lts-jdk21
USER root
# https://www.jenkins.io/doc/book/installing/docker/#downloading-and-running-jenkins-in-docker
RUN DOMAIN="download.""docker.com" \
    && REPO_URL="https://${DOMAIN}/linux/debian" \
    && apt-get update && apt-get install -y ca-certificates curl gnupg \
    && install -m 0755 -d /etc/apt/keyrings \
    && curl -fsSL "${REPO_URL}/gpg" -o /etc/apt/keyrings/docker.asc \
    && chmod a+r /etc/apt/keyrings/docker.asc \
    && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] ${REPO_URL} bookworm stable" > /etc/apt/sources.list.d/docker.list \
    && apt-get update && apt-get install -y docker-ce-cli \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

USER jenkins
