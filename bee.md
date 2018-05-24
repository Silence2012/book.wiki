bee pack -be GOOS=linux  
CGO_ENABLED=0 GOOS=linux go build -a -ldflags '-extldflags "-static"' -o target main.go
