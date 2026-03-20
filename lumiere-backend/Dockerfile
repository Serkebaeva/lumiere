FROM alpine:latest
     RUN apk add --no-cache wget unzip ca-certificates
     WORKDIR /pb
     RUN wget https://github.com/pocketbase/pocketbase/releases/download/v0.22.4/pocketbase_0.22.4_linux_amd64.zip \
         && unzip pocketbase_0.22.4_linux_amd64.zip \
         && rm pocketbase_0.22.4_linux_amd64.zip \
         && chmod +x pocketbase
     EXPOSE 8080
     CMD ["/pb/pocketbase", "serve", "--http=0.0.0.0:8080", "--dir=/pb/pb_data"]
