# Firebase emulator image with the Pub/Sub + Firestore emulators
# pre-installed.
#
# firebase-tools requires Java 25 or newer to start the emulators.
FROM eclipse-temurin:25-jre-noble

# Node.js 22 from NodeSource (matches the previous node:22-slim baseline)
# plus curl for healthchecks and ca-certificates / gnupg for the apt key.
RUN apt-get update && \
    apt-get install -y --no-install-recommends curl ca-certificates gnupg && \
    curl -fsSL https://deb.nodesource.com/setup_22.x | bash - && \
    apt-get install -y --no-install-recommends nodejs && \
    apt-get clean && rm -rf /var/lib/apt/lists/* && \
    npm install -g firebase-tools && \
    firebase setup:emulators:pubsub && \
    firebase setup:emulators:firestore && \
    firebase setup:emulators:ui

RUN useradd -m -s /bin/bash emulator && \
    mkdir -p /firebase && chown emulator:emulator /firebase

WORKDIR /firebase
COPY --chown=emulator:emulator firebase.json /firebase/firebase.json

USER emulator

EXPOSE 4000 4400 8080 9399

CMD ["firebase", "emulators:start", "--project=runops-local"]
