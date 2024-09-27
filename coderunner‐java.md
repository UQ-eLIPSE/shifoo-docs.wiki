# Local Dev Setup

```gitattributes
git checkout git@github.com:UQ-eLIPSE/coderunner-java.git
cd coderunner-java
```
```zsh
cp config.json.example config.json
docker-compose up --build
```
If everything goes well, terminal will display `coderunner-java    | Node.js + Express server started at 8070`
<br>
After building the service, run `docker-compose up` to start application
