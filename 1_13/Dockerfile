FROM golang:1.27.5-alpine

WORKDIR /usr/src/app

COPY . .

RUN <<EOF
go build
go test ./...
EOF

EXPOSE 8080

CMD ["./server"]
