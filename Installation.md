## Installation

### 🐳 Docker

* Install Docker on your machine though [this link](https://docs.docker.com/engine/install/)
* Check if Docker is running correctly by deploying the hello world image
```
sudo docker run hello-world
```

* If the hello world image works you can now deploy the latest version of FlareHTTP
```
docker run -d --name flarehttp -p 80:8080 -e NODE_ENV=production ghcr.io/rflintstone/flarehttp:main
```

### 🔥 Non-Docker

* Clone and enter the project
```
git clone https://github.com/RFlintstone/FlareHTTP.git FlareHTTP
cd FlareHTTP
```
* Install dependencies
```
npm i
```
* Start the environment
```
npm start           # Development environment
npm run production  # Production environment
```

