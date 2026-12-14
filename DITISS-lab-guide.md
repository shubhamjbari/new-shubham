# DITISS NDC lab guide: Assignments 1-5

Type commands one at a time. In vim: /^## jumps between assignments, /SHOT finds screenshots.

## 0. Before you start

VM                    Adapter                    Address                   Used in
Firewall/VPN server   WAN bridged, LAN internal  WAN DHCP, LAN .125.10     1,2,5
Client 1              internal                   192.168.125.15 (.30 in 2,5)  1,2,5
Client 2              internal                   192.168.125.20            1
Kali / VPN client     bridged                    DHCP                      2,3,5

ens33 = WAN, ens34 = LAN. Check your names with: ip -br a
Snapshot each clean VM. Blur passwords and keys in screenshots.
First screenshot on each VM: hostname; ip -br a; date

## 1. Stateful inspection firewall

### 1.1 Addresses (firewall)

    sudo ip addr add 192.168.125.10/24 dev ens34
    sudo ip link set ens34 up
    sudo resolvectl dns ens33 192.168.72.20

Clients (use .20 on client 2):

    sudo ip addr add 192.168.125.15/24 dev ens33
    sudo ip route replace default via 192.168.125.10
    sudo resolvectl dns ens33 192.168.72.20

192.168.72.20 and 192.168.74.254 must be reachable in your lab.

### 1.2 Base rules (firewall)

    sudo sysctl -w net.ipv4.ip_forward=1
    sudo iptables -F
    sudo iptables -t nat -F
    sudo iptables -P INPUT DROP
    sudo iptables -P FORWARD DROP
    sudo iptables -P OUTPUT ACCEPT
    sudo iptables -A INPUT -i lo -j ACCEPT
    sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
    sudo iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
    sudo iptables -A FORWARD -m conntrack --ctstate INVALID -j DROP

### 1.3 DNS and ping

    sudo iptables -A FORWARD -s 192.168.125.0/24 -d 192.168.72.20 -p udp --dport 53 -j ACCEPT
    sudo iptables -A FORWARD -s 192.168.125.0/24 -d 192.168.72.20 -p tcp --dport 53 -j ACCEPT
    sudo iptables -A FORWARD -s 192.168.125.15 -d 192.168.74.254 -p icmp --icmp-type echo-request -j ACCEPT

### 1.4 Client 1 sites

    sudo iptables -A FORWARD -s 192.168.125.15 -d redhat.com,www.redhat.com -p tcp -m multiport --dports 80,443 -j ACCEPT
    sudo iptables -A FORWARD -s 192.168.125.15 -d python.org,www.python.org -p tcp -m multiport --dports 80,443 -j ACCEPT
    sudo iptables -A FORWARD -s 192.168.125.15 -d wikipedia.org,www.wikipedia.org -p tcp -m multiport --dports 80,443 -j ACCEPT
    sudo iptables -A FORWARD -s 192.168.125.15 -d ibm.com,www.ibm.com -p tcp -m multiport --dports 80,443 -j ACCEPT

### 1.5 Client 2 sites

    sudo iptables -A FORWARD -s 192.168.125.20 -d microsoft.com,www.microsoft.com -p tcp -m multiport --dports 80,443 -j ACCEPT
    sudo iptables -A FORWARD -s 192.168.125.20 -d cdac.in,www.cdac.in -p tcp -m multiport --dports 80,443 -j ACCEPT
    sudo iptables -A FORWARD -s 192.168.125.20 -d micromax.in,www.micromax.in -p tcp -m multiport --dports 80,443 -j ACCEPT

### 1.6 Sites for all clients
If a name is not found, remove it and run the command again.

    sudo iptables -A FORWARD -s 192.168.125.0/24 -d google.com,www.google.com -p tcp -m multiport --dports 80,443 -j ACCEPT
    sudo iptables -A FORWARD -s 192.168.125.0/24 -d sbi.co.in,www.sbi.co.in,sbi.bank.in,www.sbi.bank.in -p tcp -m multiport --dports 80,443 -j ACCEPT
    sudo iptables -A FORWARD -s 192.168.125.0/24 -d onlinesbi.sbi,onlinesbi.sbi.bank.in -p tcp -m multiport --dports 80,443 -j ACCEPT
    sudo iptables -A FORWARD -s 192.168.125.0/24 -d hdfcbank.com,www.hdfcbank.com,hdfc.bank.in,www.hdfc.bank.in -p tcp -m multiport --dports 80,443 -j ACCEPT

### 1.7 Log, block, NAT (add last)

    sudo iptables -A FORWARD -m limit --limit 5/min -j LOG --log-prefix "FW-DROP: "
    sudo iptables -A FORWARD -j REJECT
    sudo iptables -t nat -A POSTROUTING -s 192.168.125.0/24 -o ens33 -j MASQUERADE

### 1.8 Test (both clients)

    curl -I --max-time 8 https://www.python.org      # client 1 only
    curl -I --max-time 8 https://www.microsoft.com   # client 2 only
    curl -I --max-time 8 https://www.google.com      # both
    curl -I --max-time 8 https://www.youtube.com     # neither
    ping -c3 192.168.74.254                          # client 1 only

Allowed site fails: its IP changed. Run its rule again with -I FORWARD 3 instead of -A FORWARD.

### SHOT list 1
1. ip -br a and ip route on firewall and clients
2. Commands typed, and: sudo iptables -S
3. sudo iptables -L -v -n ; sudo iptables -t nat -L -v -n
4. Tests on client 1
5. Tests on client 2
6. Ping works on client 1, fails on client 2
7. nslookup google.com 192.168.72.20
8. sudo journalctl -k | grep FW-DROP | tail

## 2. Port forwarding, attacks, fail2ban

Flood only inside your own lab. WANIP = firewall WAN address.

### 2.1 Client (192.168.125.30, gateway .10)

    sudo apt install -y openssh-server fail2ban
    mkdir ~/site
    cd ~/site
    echo '<h1>Internal site on client</h1>' > index.html
    python3 -m http.server 7000

### 2.2 Firewall

    sudo sysctl -w net.ipv4.ip_forward=1
    sudo iptables -F
    sudo iptables -t nat -F
    sudo iptables -P INPUT ACCEPT
    sudo iptables -P FORWARD DROP
    sudo iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
    sudo iptables -A FORWARD -i ens34 -o ens33 -j ACCEPT
    sudo iptables -t nat -A PREROUTING -i ens33 -p tcp --dport 80 -j DNAT --to 192.168.125.30:7000
    sudo iptables -t nat -A PREROUTING -i ens33 -p tcp --dport 7000 -j DNAT --to 192.168.125.30:7000
    sudo iptables -t nat -A PREROUTING -i ens33 -p tcp --dport 22 -j DNAT --to 192.168.125.30:22
    sudo iptables -A FORWARD -i ens33 -d 192.168.125.30 -p tcp -m multiport --dports 22,7000 -j ACCEPT
    sudo iptables -t nat -A POSTROUTING -o ens33 -j MASQUERADE

From Kali: open http://WANIP, then: ssh user@WANIP

### 2.3 Scan (Kali)

    sudo nmap -sS -sV -p- WANIP      # expect 22, 80, 7000

### 2.4 Ping flood
Firewall, terminal 1: htop
Firewall, terminal 2:

    sudo apt install -y nload
    nload ens33

Kali (capture, then Ctrl+C):

    sudo hping3 --icmp --flood WANIP

Firewall, then attack again:

    sudo iptables -A INPUT -p icmp --icmp-type echo-request -m limit --limit 1/s --limit-burst 5 -j ACCEPT
    sudo iptables -A INPUT -p icmp --icmp-type echo-request -j DROP
    sudo iptables -L INPUT -v -n

### 2.5 SYN flood
Kali (do not use --rand-source):

    sudo hping3 -S -p 80 --flood WANIP

Client:

    ss -tn state syn-recv | wc -l

Firewall (port 7000 because DNAT happens first), then attack again:

    sudo iptables -I FORWARD 1 -i ens33 -d 192.168.125.30 -p tcp --dport 7000 --syn -m recent --name SYNF --set
    sudo iptables -I FORWARD 2 -i ens33 -d 192.168.125.30 -p tcp --dport 7000 --syn -m recent --name SYNF --update --seconds 1 --hitcount 10 -j DROP
    sudo iptables -L FORWARD -v -n

### 2.6 SSH limit: 15 new connections in 3 seconds

    sudo iptables -I FORWARD 1 -i ens33 -d 192.168.125.30 -p tcp --dport 22 --syn -m recent --name SSHC --set
    sudo iptables -I FORWARD 2 -i ens33 -d 192.168.125.30 -p tcp --dport 22 --syn -m recent --name SSHC --update --seconds 3 --hitcount 16 -j DROP

Kali:

    for i in $(seq 1 25); do nc -z -v -w1 WANIP 22 & done; wait

### 2.7 fail2ban (client)

    sudo nano /etc/fail2ban/jail.local

File contents:

    [sshd]
    enabled = true
    maxretry = 5
    findtime = 4m
    bantime = 3m
    bantime.increment = true
    bantime.multipliers = 1 2 4 8 16 32

    sudo systemctl restart fail2ban

Kali: type wrong passwords with ssh user@WANIP (5 failures).

    sudo fail2ban-client status sshd

Wait 3 minutes, attack again: second ban is 6 minutes.

### SHOT list 2
1. Addresses on all three VMs
2. Web server on 7000
3. sudo iptables -t nat -L -v -n
4. Kali browser at WANIP
5. SSH to WANIP landing on client
6. nmap result
7. Ping flood before rule: hping3, htop, nload
8. Ping rules, counters, resources after
9. SYN flood before and after, SYNF counters
10. SSH loop and SSHC DROP counter
11. jail.local and failed logins
12. Banned IP in status
13. sudo grep -E 'Ban|Unban' /var/log/fail2ban.log

## 3. Snort

    sudo apt update
    sudo apt install -y snort
    sudo nano /etc/snort/rules/local.rules

Rules (Snort 2.9):

    alert icmp any any -> 8.8.8.8 any (msg:"Ping to 8.8.8.8"; itype:8; sid:1000001; rev:1;)
    alert udp any any -> any 53 (msg:"Facebook DNS lookup"; content:"|08|facebook|03|com|00|"; nocase; sid:1000002; rev:1;)
    alert tcp any any -> any 443 (msg:"Facebook HTTPS access"; flow:to_server,established; content:"facebook.com"; nocase; sid:1000003; rev:1;)
    alert udp any any -> any 53 (msg:"Instagram DNS lookup"; content:"|09|instagram|03|com|00|"; nocase; sid:1000004; rev:1;)
    alert tcp any any -> any 443 (msg:"Instagram HTTPS access"; flow:to_server,established; content:"instagram.com"; nocase; sid:1000005; rev:1;)
    alert icmp any any -> any any (msg:"ICMP larger than 128 bytes"; dsize:>128; sid:1000006; rev:1;)
    alert icmp any any -> any any (msg:"ICMP TTL below 5"; ttl:<5; sid:1000007; rev:1;)
    alert tcp any any -> $HOME_NET any (msg:"Port scan"; flags:S; detection_filter:track by_src, count 20, seconds 5; sid:1000008; rev:1;)
    alert icmp any any -> $HOME_NET any (msg:"Ping flood"; itype:8; detection_filter:track by_src, count 100, seconds 1; sid:1000009; rev:1;)

Check and run:

    sudo snort -T -c /etc/snort/snort.conf -i ens33
    sudo snort -A console -q -k none -c /etc/snort/snort.conf -i ens33

Trigger (SNORTIP = Snort VM):

    ping -c3 8.8.8.8                                  # Snort VM
    sudo resolvectl flush-caches                      # Snort VM
    curl -I https://www.facebook.com                  # Snort VM
    curl -I https://www.instagram.com                 # Snort VM
    ping -c3 -s 200 SNORTIP                           # Kali
    ping -c3 -t 4 SNORTIP                             # Kali
    sudo nmap -sS -p 1-1000 SNORTIP                   # Kali
    sudo hping3 --icmp --flood SNORTIP                # Kali

### SHOT list 3
1. snort -V and interface address
2. local.rules
3. Successful snort -T
4. Seven tests, each command beside its alert

## 4. Nagios SSH monitoring

SERVERIP = Nagios server, CLIENTIP = client.

### 4.1 Client

    sudo apt update
    sudo apt install -y openssh-server nagios-nrpe-server monitoring-plugins
    sudo nano /usr/lib/nagios/plugins/check_ssh_service.sh

Script (required by the question):

    #!/bin/bash
    if systemctl is-active --quiet ssh; then
      echo "OK - SSH is running"; exit 0
    else
      echo "CRITICAL - SSH is DOWN"; exit 2
    fi

In /etc/nagios/nrpe.cfg:

    allowed_hosts=127.0.0.1,SERVERIP
    command[check_ssh_service]=/usr/lib/nagios/plugins/check_ssh_service.sh

    sudo chmod +x /usr/lib/nagios/plugins/check_ssh_service.sh
    sudo systemctl restart nagios-nrpe-server

### 4.2 Server

    sudo apt update
    sudo apt install -y nagios4 nagios-nrpe-plugin monitoring-plugins msmtp msmtp-mta bsd-mailx
    sudo a2enmod rewrite cgi auth_digest
    sudo htdigest -c /etc/nagios4/hdigest.users Nagios4 nagiosadmin
    sudo systemctl restart apache2

### 4.3 Email: /etc/msmtprc (Gmail app password)

    defaults
    auth on
    tls on
    tls_trust_file /etc/ssl/certs/ca-certificates.crt
    account gmail
    host smtp.gmail.com
    port 587
    from you@gmail.com
    user you@gmail.com
    password YOUR_APP_PASSWORD
    account default : gmail

    sudo chown root:msmtp /etc/msmtprc
    sudo chmod 640 /etc/msmtprc
    sudo usermod -aG msmtp nagios
    echo test | sudo -u nagios mail -s "Nagios test" admin@example.com

Set the admin address in the email line of /etc/nagios4/objects/contacts.cfg

### 4.4 /etc/nagios4/conf.d/client.cfg

    define command {
      command_name  check_nrpe_custom
      command_line  /usr/lib/nagios/plugins/check_nrpe -H $HOSTADDRESS$ -c $ARG1$
    }
    define host {
      use        linux-server
      host_name  linux-client
      address    CLIENTIP
    }
    define service {
      use                  generic-service
      host_name            linux-client
      service_description  SSH Service
      check_command        check_nrpe_custom!check_ssh_service
      check_interval       1
      retry_interval       1
      max_check_attempts   3
      contact_groups       admins
    }

    sudo nagios4 -v /etc/nagios4/nagios.cfg
    sudo systemctl restart nagios4

Web: http://SERVERIP/nagios4
If denied, allow your network in /etc/apache2/conf-enabled/nagios4-cgi.conf

### 4.5 Test (client)

    sudo systemctl stop ssh.socket ssh      # alert in about 3 minutes
    sudo systemctl start ssh                # recovery email

### SHOT list 4
1. Script and NRPE config
2. On server: /usr/lib/nagios/plugins/check_nrpe -H CLIENTIP -c check_ssh_service
3. client.cfg and contact entry
4. nagios4 -v with zero errors
5. Web UI: host UP, SSH OK
6. SSH stopped
7. Web UI CRITICAL
8. Alert email
9. Recovery status and email
10. sudo grep NOTIFICATION /var/log/nagios4/nagios.log

## 5. OpenVPN, certificates, split tunnel

VPN server (bridged WAN, LAN .10), web server .30, client on bridged side.

### 5.1 Web server (.30, gateway .10)

    sudo apt install -y apache2
    echo '<h1>Internal website</h1>' | sudo tee /var/www/html/index.html

### 5.2 Certificates (VPN server)

    sudo apt update
    sudo apt install -y openvpn easy-rsa
    make-cadir ~/ca
    cd ~/ca
    ./easyrsa init-pki
    ./easyrsa build-ca nopass
    ./easyrsa build-server-full server nopass
    ./easyrsa build-client-full client1 nopass
    ./easyrsa gen-dh
    openvpn --genkey secret ta.key
    sudo cp pki/ca.crt pki/issued/server.crt pki/private/server.key pki/dh.pem ta.key /etc/openvpn/server/

### 5.3 /etc/openvpn/server/server.conf
No redirect-gateway line = split tunnel.

    port 1194
    proto udp
    dev tun
    topology subnet
    server 10.8.0.0 255.255.255.0
    ca ca.crt
    cert server.crt
    key server.key
    dh dh.pem
    tls-crypt ta.key
    remote-cert-tls client
    push "route 192.168.125.0 255.255.255.0"
    keepalive 10 120
    persist-key
    persist-tun
    verb 3

### 5.4 Start and route

    sudo systemctl enable --now openvpn-server@server
    sudo sysctl -w net.ipv4.ip_forward=1
    sudo iptables -F
    sudo iptables -t nat -F
    sudo iptables -P FORWARD DROP
    sudo iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
    sudo iptables -A FORWARD -i tun0 -o ens34 -d 192.168.125.30 -p tcp --dport 80 -j ACCEPT
    sudo iptables -t nat -A POSTROUTING -s 10.8.0.0/24 -o ens34 -j MASQUERADE

### 5.5 Client profile: ~/ca/client1.ovpn (replace WANIP)

    client
    dev tun
    proto udp
    remote WANIP 1194
    nobind
    persist-key
    persist-tun
    remote-cert-tls server
    verb 3
    ca ca.crt
    cert client1.crt
    key client1.key
    tls-crypt ta.key

    cd ~/ca
    cp pki/ca.crt .
    cp pki/issued/client1.crt .
    cp pki/private/client1.key .
    scp client1.ovpn ca.crt client1.crt client1.key ta.key user@CLIENT:~/

### 5.6 Test (client, not on a 192.168.125.x network)
Before VPN:

    curl --max-time 5 http://192.168.125.30     # must fail
    ip route
    curl ifconfig.me

Connect:

    sudo openvpn --config client1.ovpn

Second terminal:

    ip route
    curl http://192.168.125.30
    curl ifconfig.me                             # unchanged
    traceroute -n 8.8.8.8                        # not through tun0

### SHOT list 5
1. Website on .30
2. Certificate generation, ls pki/issued
3. server.conf and systemctl status openvpn-server@server
4. ip -br a showing tun0, iptables rules
5. Client profile and ls of certificate files
6. Website failing before VPN, route table
7. Initialization Sequence Completed
8. Website through VPN
9. Route table after connecting
10. traceroute and curl ifconfig.me
11. sudo journalctl -u openvpn-server@server | grep client1
