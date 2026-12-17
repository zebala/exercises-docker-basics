FROM ubuntu:24.04

RUN <<EOF
apt-get update
apt-get install -y curl
curl -sL https://deb.nodesource.com/setup_16.x | bash
apt-get install -y nodejs
EOF

EXPOSE 5001

WORKDIR /usr/src/app

COPY . .

RUN <<EOF
npm install
npm run build
npm install -g serve
EOF

CMD ["serve", "-s", "-l", "5001", "build"]
