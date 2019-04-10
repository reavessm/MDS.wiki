1. My containers can't talk to the host?
run `sudo iptables -I INPUT -i docker0 -j ACCEPT` on the host to allow all traffic to the docker interface