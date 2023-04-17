## Updating

### 🐳 Docker
* Remove your existing Docker container
* Follow the docker instructions on the [installation page](https://github.com/RFlintstone/FlareHTTP/wiki/Installation)

### 🔥 Non-Docker

* Go to folder and update code with GIT
```
cd /location/flarehttp/
git fetch --all
```
* Install new dependencies
```
npm i
```
* Start the environment
```
npm start           # Development environment
npm run production  # Production environment
```