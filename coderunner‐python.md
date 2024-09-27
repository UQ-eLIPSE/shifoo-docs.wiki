```gitattributes
git clone git@github.com:UQ-eLIPSE/coderunner-python.git
cd coderunner-python
```
```zsh
cp config.json.example config.json
docker-compose up --build
```
If everything goes well, terminal will display `coderunner-python    | Node.js + Express server started at 5000`
<br>
After building the service, run `docker-compose up` to start the application 