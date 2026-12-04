# Docker Setup

Is README me project ko Docker ke through build aur run karne ke sare commands aur unke explanation diye hain.

## Docker installation verify karein

```powershell
docker --version
```

`docker --version` Docker ka installed version dikhata hai.

Docker Desktop start karein aur container ke liye ready hone tak wait karein:

```powershell
docker info
```

`docker info` Docker Engine ki information dikhata hai. Agar Docker chal raha hai, to ye command Docker details return karegi.

## Project directory me jayein

```powershell
cd C:\Users\HP\Desktop\projects\backend-learning
```

`cd` current terminal directory ko project folder me change karta hai.

## Docker image build karein

```powershell
docker build -t my-node-app:latest .
```

- `docker build`: Dockerfile ke instructions ke according image build karta hai.
- `-t my-node-app:latest`: Local image ko `my-node-app` naam aur `latest` tag deta hai.
- `.`: Current folder ko build context ke liye use karta hai.
- Dockerfile ke according project dependencies install hoti hain aur port `5000` expose hota hai.

## Docker images dekhein

```powershell
docker images
```

`docker images` local machine par available sabhi Docker images ki list dikhata hai.

## Docker container run karein

```powershell
docker run --name backend-container -p 5000:5000 --env-file .env my-node-app:latest
```

- `docker run`: Image se naya container start karta hai.
- `--name backend-container`: Container ko `backend-container` naam deta hai.
- `-p 5000:5000`: Host ke port `5000` ko container ke port `5000` se map karta hai.
- `--env-file .env`: Project ki `.env` file ke environment variables container me load karta hai.
- `my-node-app:latest`: Container start karne ke liye use hone wali local image hai.

Container start hone ke baad terminal par ye message aa sakta hai:

```text
Server is running on port: 5000
```

## Container ko background me run karein

```powershell
docker run -d --name backend-container -p 5000:5000 --env-file .env my-node-app:latest
```

- `-d`: Container ko detached ya background mode me run karta hai.
- Baki flags aur image naam upar wali command jaise hi hain.

## Server test karein

Browser me:

```text
http://localhost:5000
```

Ya PowerShell se HTTP request bhejein:

```powershell
Invoke-WebRequest http://localhost:5000
```

`Invoke-WebRequest` server par request bhejti hai aur response dikhati hai.

## Running containers dekhein

```powershell
docker ps
```

`docker ps` abhi chal rahe containers ki list dikhata hai.

Saare containers, including stopped containers, dekhne ke liye:

```powershell
docker ps -a
```

- `-a`: Sabhi containers dikhata hai, chahe chal rahe hon ya stopped hon.

## Container logs dekhein

```powershell
docker logs backend-container
```

`docker logs` container ka output aur server ke console logs dikhata hai.

Logs continuously follow karne ke liye:

```powershell
docker logs -f backend-container
```

- `-f`: Naye logs aate hi live dikhata hai.
- Live logs band karne ke liye `Ctrl+C` dabayein.

## Container me terminal access karein

```powershell
docker exec -it backend-container powershell
```

- `docker exec`: Chal rahe container ke andar command execute karta hai.
- `-it`: Interactive terminal deta hai.
- `backend-container`: Target container ka naam hai.
- `powershell`: Container ke andar start hone wala shell hai.

Container ke andar se bahar aane ke liye:

```powershell
exit
```

`exit` container ke shell ko band karta hai.

## Container stop karein

```powershell
docker stop backend-container
```

`docker stop` specified running container ko gracefully stop karta hai.

## Container start karein

```powershell
docker start backend-container
```

`docker start` pehle se stopped container ko dobara start karta hai.

## Container restart karein

```powershell
docker restart backend-container
```

`docker restart` container ko stop aur fir dobara start karta hai.

## Container remove karein

Pehle container stop karein:

```powershell
docker stop backend-container
```

`docker stop` container ko band karta hai.

Phir container delete karein:

```powershell
docker rm backend-container
```

`docker rm` stopped container ko remove karta hai.

Running container ko bina stop kiye force remove karne ke liye:

```powershell
docker rm -f backend-container
```

- `-f`: Running container ko forcefully remove karta hai.

## Docker image remove karein

```powershell
docker rmi my-node-app:latest
```

`docker rmi` local Docker image ko remove karta hai.

## Docker Hub par login karein

Docker Hub account se login karne ke liye:

```powershell
docker login
```

`docker login` Docker Hub username aur password ya Personal Access Token ke liye authentication prompt karta hai.

## Docker image ko Docker Hub ke naam se tag karein

Pehle local image ko Docker Hub repository name ke format me tag karein:

```powershell
docker tag my-node-app:latest abhiishek2003/my-node-app:latest
```

- `docker tag`: Existing local image ko naya Docker Hub repository name aur tag deta hai.
- `my-node-app:latest`: Local source image aur uska tag hai.
- `abhiishek2003/my-node-app:latest`: Docker Hub repository aur remote image tag hai.

Tagged image verify karein:

```powershell
docker images
```

`docker images` me `my-node-app` aur `abhiishek2003/my-node-app` dono images dikhenge.

## Docker Hub par image push karein

```powershell
docker push abhiishek2003/my-node-app:latest
```

`docker push` tagged image ko Docker Hub repository `abhiishek2003/my-node-app` me upload karta hai.

Push ke baad Docker Hub par image ki public ya private visibility ke according available hogi.

## Dockerfile ka Docker explanation

```dockerfile
FROM node
```

`FROM node` official Node.js base image use karta hai.

```dockerfile
WORKDIR /app
```

`WORKDIR /app` container ke andar working directory ko `/app` set karta hai.

```dockerfile
COPY package*.json ./
```

`COPY package*.json ./` package.json aur package-lock.json ko `/app` folder me copy karta hai.

```dockerfile
RUN npm install
```

`RUN npm install` Docker image build karte waqt dependencies install karta hai.

```dockerfile
COPY . .
```

`COPY . .` project ki baaki files ko container ke `/app` folder me copy karta hai.

```dockerfile
EXPOSE 5000
```

`EXPOSE 5000` batata hai ki application port `5000` par available hai.

```dockerfile
CMD ["node", "server.js"]
```

`CMD ["node", "server.js"]` container start hone par Node.js server ko execute karta hai.
