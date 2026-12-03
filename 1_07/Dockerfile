FROM ubuntu:24.04

RUN apt-get update -y && apt-get install curl -y

WORKDIR /root/

COPY script.sh .

CMD ["./script.sh"]
