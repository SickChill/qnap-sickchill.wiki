REQ: Docker
```bash
git clone git@github.com:SickRage/qnap-sickrage.git
cd qnap-sickrage
sudo docker run -it --rm -v ${PWD}:/qnap-sickrage mrmoneyc/docker-qdk bash -c "cd /qnap-sickrage; qbuild"
```