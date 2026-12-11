# How-to:
Build docker image:

    docker build . -t openidentityplatform/openig

Run image

    docker run -h openig-01.domain.com -p 8080:8080 --name openig-01 openidentityplatform/openig

## Run OpenIG over HTTPS

Use the `openig-https.sh` command to start Tomcat with HTTPS on port 8443. Mount a PEM certificate chain as `/run/openig-tls/tls.crt` and a PEM private key as `/run/openig-tls/tls.key`. The `openig` user (UID 1001) needs read access to both files. In this mode, the HTTP health check uses port 8080 on the container's loopback interface.

See [Run an OpenIG Container with a Self-Signed Certificate](../openig-doc/src/main/asciidoc/gateway-guide/chap-install.adoc#docker-https) for a complete example and load balancer configuration.
