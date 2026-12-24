sudo iptables --version

sudo iptables -L -v -n

sudo iptables -A INPUT -i lo -j ACCEPT

sudo iptables -L -v -n

sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

sudo iptables -L -v -n

sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT

sudo iptables -L -v -n

sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT

sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT

sudo iptables -L -v -n

sudo iptables -A INPUT -p icmp --icmp-type echo-request -j DROP

sudo iptables -L -v -n

sudo iptables -P INPUT DROP

sudo iptables -L -v -n

sudo iptables -P FORWARD DROP

sudo iptables -L -v -n

sudo apt update

sudo apt install iptables-persistent

sudo netfilter-persistent save

sudo cat /etc/iptables/rules.v4

sudo netfilter-persistent reload

sudo iptables -L -v -n

ping -c 4 8.8.8.8

ping -c 4 google.com

ip addr

sudo iptables -L INPUT -v -n

ping -c 4 10.0.2.15

sudo iptables -L INPUT -v -n

sudo ss -tlnp | grep ':22'

dpkg -l | grep openssh-server

sudo systemctl start ssh

sudo ss -tlnp | grep ':22'

ssh localhost

sudo iptables -L -v -n

sudo netfilter-persistent save

sudo systemctl enable netfilter-persistent

sudo systemctl start netfilter-persistent

sudo iptables -L -v -n

sudo systemctl is-enabled netfilter-persistent

sudo systemctl is-active netfilter-persistent

sudo reboot

sudo iptables -L -v -n
