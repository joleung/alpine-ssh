FROM alpine:3.25

RUN apk update && apk upgrade && apk add openssh-client bash zip

ADD cloudflared-linux-arm64 /usr/bin/cloudflared

CMD ["ssh"]
