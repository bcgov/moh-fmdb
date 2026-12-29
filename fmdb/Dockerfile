FROM maven:3.9-eclipse-temurin-25-noble AS build-stage
RUN mkdir -p /home/fmdb

# Trust the enterprise certificate authority (CA).
ARG CA_ROOT=${CA_ROOT}
COPY ${CA_ROOT}* /usr/local/share/ca-certificates/${CA_ROOT}
RUN if [ -f /usr/local/share/ca-certificates/${CA_ROOT} ]; then \
    keytool -import -trustcacerts \
    -alias zscaler-root-ca \
    -file /usr/local/share/ca-certificates/${CA_ROOT} \
    -keystore $JAVA_HOME/lib/security/cacerts \
    -storepass changeit; \
    fi

# Add custom error handling library.
COPY fmdb/errorhandler-1.0.jar /home/fmdb
RUN mvn install:install-file \
-Dfile=/home/fmdb/errorhandler-1.0.jar \
-DgroupId=com.cgi.fmdb \
-DartifactId=errorhandler \
-Dversion=1.0 \
-Dpackaging=jar \
-DgeneratePom=true

# Add custom styling library.
COPY fmdb/lib /home/fmdb/lib
RUN mvn install:install-file \
-Dfile=/home/fmdb/lib/aristo-1.0.1.jar \
-DgroupId=org.primefaces.themes \
-DartifactId=aristo \
-Dversion=1.0.1 \
-Dpackaging=jar \
-DgeneratePom=true

# Copy in build artifacts.
COPY fmdb/FMDB-ear /home/fmdb/FMDB-ear
COPY fmdb/FMDB-ejb /home/fmdb/FMDB-ejb
COPY fmdb/FMDB-war /home/fmdb/FMDB-war
COPY fmdb/FMDB-war-pub /home/fmdb/FMDB-war-pub
COPY fmdb/pom.xml /home/fmdb

# Build the project.
RUN mvn -f /home/fmdb/pom.xml clean package

FROM payara/server-full:7.2026.4-jdk25

# Add extra CA certificates (the SwissSign root and intermediates) to Payara's truststore.
# Payara reads this store, not the JDK's, because domain.xml sets
# -Djavax.net.ssl.trustStore=${com.sun.aas.instanceRoot}/config/cacerts.p12
# SSL_TRUST_BASE64 is a base64-encoded PEM bundle of one or more certificates. The build
# skips this step if it is empty (for example in local development builds).
ARG SSL_TRUST_BASE64
RUN if [ -n "$SSL_TRUST_BASE64" ]; then \
      set -e; \
      echo "$SSL_TRUST_BASE64" | base64 -d > /tmp/ca-bundle.pem; \
      awk '/BEGIN CERTIFICATE/{n++} n>0{print > ("/tmp/ca-" n ".pem")}' /tmp/ca-bundle.pem; \
      for f in /tmp/ca-[0-9]*.pem; do \
        keytool -importcert -noprompt -trustcacerts -alias "extra-$(basename "$f" .pem)" -file "$f" \
          -keystore /opt/payara/appserver/glassfish/domains/domain1/config/cacerts.p12 \
          -storetype PKCS12 -storepass changeit; \
      done; \
      rm -f /tmp/ca-bundle.pem /tmp/ca-*.pem; \
    fi

# For more information regarding custom Payara docker images see the docs:
# https://docs.payara.fish/community/docs/7.2025.1.Beta1/Technical%20Documentation/Payara%20Server%20Documentation/Payara%20Server%20Docker%20Image.html
COPY fmdb/pre-boot-commands.asadmin $PREBOOT_COMMANDS
COPY --from=build-stage /home/fmdb/FMDB-ear/target/FMDB-ear.ear $DEPLOY_DIR
COPY fmdb/postgresql-42.4.0.jar /opt/payara/appserver/glassfish/domains/domain1/lib