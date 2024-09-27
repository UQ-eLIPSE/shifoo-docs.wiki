```gitattributes
git clone git@github.com:UQ-eLIPSE/shifoo-server.git
cd shifoo-server
git checkout develop
```
```zsh
cp config.json.example config.json
npm i -g rimraf
yarn
docker-compose up --build
```
If everything went well, terminal will display `shifoo-server    | {"level":30,"time":1656905729787,"pid":43,"hostname":"d4fde25f7fb1","msg":"Node.js + Express server started at 8000"}.`
<br>
Once built, run `yarn docker:migrate`
<br>
For future uses, `docker-compose up` to run application