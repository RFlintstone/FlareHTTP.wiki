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

### ‼️Environment file
Make sure you have set up the `.env` correctly in both cases. <br>
For both the Docker and non-Docker installation, you need to copy `.env.example` manually and rename it to `.env`. <br>
By default the `.env.example` file is setup to run FlareHTTP on `127.0.0.1:8080` with views and the API endpoints enabled. 