FROM golang:1.16

WORKDIR /usr/src/app

COPY . .

RUN <<EOF
go mod download
go build
go test ./...
EOF

EXPOSE 8080

CMD ["./server"]
