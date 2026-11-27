# docker_lamp
A docker container for a LAMP server for local development

## How to use
 - Rename ```.env-sample``` to ```.env``` and change its values to your likings.
 - Use ```mkcert -cert-file ssl.crt -key-file ssl.key $SERVER_NAME localhost 127.0.0.1 ::1``` (change $SERVER_NAME accordingly) and move the resulting files to ```/config/ssl```.
 
 Now run ```docker compose up -d``` and visit $SERVER_NAME.


