Run:
```
docker run -d --name clickthatburg -v "$PWD":/usr/src/app -w /usr/src/app --expose 8020 --label traefik.frontend.entryPoints=http node npm start
```