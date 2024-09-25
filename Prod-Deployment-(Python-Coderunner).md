```zsh
ssh <uq_username>@mango.eait.uq.edu.au
triton profile set shifoox
triton instance create --name=shifoo-py313x-001 --network=zones webproject z1-standard
triton instance tag set shifoo-py311x-001 triton.cns.services=shifoo-py311x
```
ssh into the zone
<br>
Generate keys
```zsh
ssh-keygen # Type /root/.ssh/id_rsa_coderunner_python
cat ~/.ssh/id_rsa_coderunner_python.pub
```
Copy key and place in deploy keys for `coderunner-python` repository.
Repeat for `coderunner-server`
```zsh
eval "$(ssh-agent -s)" # Start ssh agent
ssh-add ~/.ssh/id_rsa_coderunner_python
```

```zsh
git clone git@github.com:UQ-eLIPSE/coderunner-python.git
```
Install python and its dependencies
```zsh
sudo apt-get update && sudo apt-get upgrade
sudo apt-get install python3.11
sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.12 1
sudo update-alternatives --config python3 # Choose python3.12
python3 --version # Should be python3.12
sudo apt install python3-pip
apt install build-essential tcl tk tcl-dev tk-dev xvfb x11-apps x11-utils
python3.12 -m pip install numpy scipy matplotlib ipython jupyter pandas sympy nose
# If the above didn't work try: pip install numpy scipy matplotlib ipython jupyter pandas sympy nose
```
```zsh
cd coderunner-python
cp config.json.example config.json
cat config.json
```
Should show
```json
{
    "API_KEY": "SECRET_KEY",
    "PORT": 5000,
    "MAX_PROC_TIMEOUT": 10000,
    "PYTHON_PATH": "/home/monkey/dependencies",
    "CODERUNNER_TEMP_DIR": "/home/monkey/tmp",
    "REMOVE_LOGGING": true
}
```
Install dependencies
```zsh
ssh-add -D # Clear identities
ssh-add ~/.ssh/id_rsa_coderunner_server
yarn
```
Create Code Monkey Executor User
```zsh
USER=monkey
adduser --disabled-password --gecos "" ${USER}
USER_HOME=$(getent passwd monkey | cut -d: -f6)
yarn build
cp --recursive --target-directory=${USER_HOME} node_modules dist dependencies
mkdir ${USER_HOME}/tmp
chown -R ${USER}:${USER} ${USER_HOME}
```
nginx config <br>
1. `vim /etc/nginx/frameworks-enabled/monkey.conf`
2. Paste the following
```nginx
location /ping { access_log off; return 200 'pong'; }
location /run { if ($request_method = 'POST') { proxy_pass http://localhost:5000; } }
```
3. `vim /etc/nginx/conf.d/auth.conf`
4. Comment line 19 `  # default             "allow:user:*";`
5. Uncomment line 20 (disables SSO): `default              "allow:*";`
6. After `:wq` Run `nginx -t`. Make sure the syntax in the `conf` file is `ok` and the test is `successful`
7. Finally, `systemctl restart nginx`

Monkey Service

1. `vim /etc/systemd/system/monkey.service`
2. Paste the following:
```service
[Unit]
Description=ShiFoo Python3.11 Code Executor.
[Service]
Type=simple
User=monkey
ExecStart=/usr/bin/node /home/monkey/dist/src/index.js
Restart=always
Restart=10
[Install]
WantedBy=multi-user.target
```
3. systemctl enable monkey
4. systemctl daemon-reload
5. systemctl restart monkey
6. systemctl status monkey
