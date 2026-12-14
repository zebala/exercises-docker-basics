FROM ubuntu:24.04

# install curl
RUN apt-get update && apt-get install curl -y

WORKDIR /usr/src/app

COPY script.sh .

CMD ["./script.sh"]
