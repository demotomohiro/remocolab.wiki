# Welcome to the remocolab wiki!

## How to use [XRDP](http://xrdp.org/)
```
!pip install git+https://github.com/demotomohiro/remocolab.git
import remocolab
remocolab.setupSSHD()

!apt install xfce4 xrdp
!adduser xrdp ssl-cert
!service xrdp start
```

Run following command on client PC for local port forwarding.
(Replace port number and host name to the one used to connect to the ssh server on colab)
```
ssh -o UserKnownHostsFile=/dev/null -o VisualHostKey=yes -L 13389:localhost:3389 -p xxxx colab@0.tcp.jp.ngrok.io
```

Run remote desktop client and connect to localhost:13389.