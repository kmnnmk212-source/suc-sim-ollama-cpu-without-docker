# suc-sim-ollama-cpu-without-docker
run  sim with ollama models on  cpu without docker free




from



https://github.com/waleedlatif1/sim

It will work with older versions of Windows, even though it was developed for newer versions.

https://github.com/waleedlatif1/sim

git clone https://github.com/waleedlatif1/sim.git
cd sim/sim


تمام 👌 المشكلة لسه إنك بعد ما نزلت Node.js جوه WSL، مازلت بتستعمل npm بتاع Windows (/mnt/c/Program Files/nodejs/npm).

يعني خطوات التثبيت نجحت، لكن لازم تتأكد إنك بتستعمل الـ Node + npm اللي في Ubuntu WSL مش اللي في Windows.

نزّل nvm:
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash

فعل nvm في الجلسة الحالية:
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"


nvm install 22

nvm use 22

المسارات لازم تكون زي: /home/m/.nvm/versions/node/v22.x.x/bin/node

which node

which npm

node -v

npm -v






rm -rf node_modules package-lock.json

npm install

npm run dev




