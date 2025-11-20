FROM alpine:latest

RUN adduser -D secureuser

WORKDIR /home/secureuser

COPY start.sh /home/secureuser/

RUN chown secureuser:secureuser /home/secureuser/start.sh

USER secureuser

ENTRYPOINT ["/home/secureuser/start.sh"]
