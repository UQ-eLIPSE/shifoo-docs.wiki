## Follow steps
```zsh
ssh <uq_username>@mango.eait.uq.edu.au
triton profile set shifoox
triton instance create --name=shifoox-java22x-001 --tag='triton.cns.services=shifoox-java22x' --network=zones webproject z1-standard
ssh root@shifoox-java22x-001.zones.eait.uq.edu.au # ssh into zone
```
Generate keys
```zsh
ssh-keygen # Type /root/.ssh/id_rsa_coderunner_java
cat ~/.ssh/id_rsa_coderunner_java.pub
```
Copy key and place in deploy keys for `coderunner-java` repository. Repeat for `coderunner-server`
```zsh
eval "$(ssh-agent -s)" # Start ssh agent
ssh-add ~/.ssh/id_rsa_coderunner_python
```
```gitattributes
git clone git@github.com:UQ-eLIPSE/coderunner-java.git
```
Configuration
```zsh
cd coderunner-java
cp config.json.example config.json
vim config.json
```
Ensure the json file looks like:
```json
{
    "API_KEY": "SECRET_KEY",
    "PORT": 8070,
    "CODERUNNER_RUN_JAVA_SCRIPT": "/home/monkey/bin/run_java.sh",
    "CODERUNNER_TEMP_DIR": "/home/monkey/tmp",
    "MAX_PROC_TIMEOUT": 30000
}
```


