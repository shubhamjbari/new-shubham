# DITISS NDC lab guide: Assignments 1-5

Dec 14, 2026 · @shubham bari

## Before you start

Do the assignments in order 1 to 5, using VirtualBox or VMware with Ubuntu Server VMs and one Kali VM. Take a snapshot of each clean VM so every assignment starts fresh.

| VM | Network adapter | Address | Used in |
| --- | --- | --- | --- |
| Firewall / VPN server | WAN: bridged; LAN: internal network | WAN: DHCP; LAN: 192.168.125.10 | 1, 2, 5 |
| Client 1 | Internal network | 192.168.125.15 (.30 in 2 and 5) | 1, 2, 5 |
| Client 2 | Internal network | 192.168.125.20 | 1 |
| Kali / VPN client | Bridged | DHCP | 2, 3, 5 |

**Screenshot rules**

- Capture the command and its output together, with the hostname in the prompt visible.
- Run `hostname; ip -br a; date` in the first screenshot of each VM.
- For every rule, show three things: the rule, the test, and the proof (counter, log or alert).
- Blur passwords and private keys.

In all commands, `ens33` is the WAN and `ens34` is the LAN. Check your real names with `ip -br a` and replace them.

### Switch to plain iptables

Do this on the firewall, client and VPN server before Assignments 1, 2 and 5, while they still have internet access.

Ubuntu, where ufw is the default front end:

```bash
sudo apt update
sudo apt install -y iptables iptables-persistent
sudo systemctl disable --now ufw
sudo systemctl disable --now firewalld
sudo systemctl enable netfilter-persistent
sudo iptables -L -n -v
```

A "not found" message for ufw or firewalld is fine. After your rules work, run `sudo netfilter-persistent save`.

RHEL, CentOS or Rocky, where firewalld is the default:

```bash
sudo dnf install -y iptables-services
sudo systemctl disable --now firewalld
sudo systemctl mask firewalld
sudo systemctl enable --now iptables
sudo iptables -F
sudo service iptables save
```

Run the save command again after adding your rules.

To go back to firewalld:

```bash
sudo systemctl disable --now iptables
sudo systemctl unmask firewalld
sudo systemctl enable --now firewalld
```

To go back to ufw:

```bash
sudo iptables -P INPUT ACCEPT
sudo iptables -P FORWARD ACCEPT
sudo iptables -F
sudo iptables -t nat -F
sudo apt install -y ufw
sudo ufw enable
```

**Screenshot:** `systemctl status ufw` or `firewalld` showing inactive, with `sudo iptables -L -n -v`.

## Assignment 1: Stateful inspection firewall

The firewall drops everything by default, allows only listed destinations for each client, and lets replies back through connection tracking. iptables cannot filter by website name reliably, so each rule uses the addresses the name resolves to when you add it.

**Step 1. Address the machines.** On the firewall:

```bash
sudo ip addr add 192.168.125.10/24 dev ens34
sudo ip link set ens34 up
```

On each client (use .20 on client 2):

```bash
sudo ip addr add 192.168.125.15/24 dev ens33
sudo ip route replace default via 192.168.125.10
sudo resolvectl dns ens33 192.168.72.20
```

These settings are lost on reboot. 192.168.72.20 and 192.168.74.254 belong to your lab network, so both must be reachable from the firewall.

**Step 2. Point the firewall at the lab DNS**, so it gets the same addresses as the clients: `sudo resolvectl dns ens33 192.168.72.20`

**Step 3. Type these commands one by one** on the firewall, in this order. iptables looks up each website name when you add the rule.

Clear old rules, set default policies and allow replies:

```bash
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
```

Allow DNS for both clients, and ping from client 1 only:

```bash
sudo iptables -A FORWARD -s 192.168.125.0/24 -d 192.168.72.20 -p udp --dport 53 -j ACCEPT
sudo iptables -A FORWARD -s 192.168.125.0/24 -d 192.168.72.20 -p tcp --dport 53 -j ACCEPT
sudo iptables -A FORWARD -s 192.168.125.15 -d 192.168.74.254 -p icmp --icmp-type echo-request -j ACCEPT
```

Client 1 websites:

```bash
sudo iptables -A FORWARD -s 192.168.125.15 -d redhat.com,www.redhat.com -p tcp -m multiport --dports 80,443 -j ACCEPT
sudo iptables -A FORWARD -s 192.168.125.15 -d python.org,www.python.org -p tcp -m multiport --dports 80,443 -j ACCEPT
sudo iptables -A FORWARD -s 192.168.125.15 -d wikipedia.org,www.wikipedia.org -p tcp -m multiport --dports 80,443 -j ACCEPT
sudo iptables -A FORWARD -s 192.168.125.15 -d ibm.com,www.ibm.com -p tcp -m multiport --dports 80,443 -j ACCEPT
```

Client 2 websites:

```bash
sudo iptables -A FORWARD -s 192.168.125.20 -d microsoft.com,www.microsoft.com -p tcp -m multiport --dports 80,443 -j ACCEPT
sudo iptables -A FORWARD -s 192.168.125.20 -d cdac.in,www.cdac.in -p tcp -m multiport --dports 80,443 -j ACCEPT
sudo iptables -A FORWARD -s 192.168.125.20 -d micromax.in,www.micromax.in -p tcp -m multiport --dports 80,443 -j ACCEPT
```

Google, SBI and HDFC for all clients. If a name is not found, remove that name and run the command again.

```bash
sudo iptables -A FORWARD -s 192.168.125.0/24 -d google.com,www.google.com -p tcp -m multiport --dports 80,443 -j ACCEPT
sudo iptables -A FORWARD -s 192.168.125.0/24 -d sbi.co.in,www.sbi.co.in,sbi.bank.in,www.sbi.bank.in -p tcp -m multiport --dports 80,443 -j ACCEPT
sudo iptables -A FORWARD -s 192.168.125.0/24 -d onlinesbi.sbi,onlinesbi.sbi.bank.in -p tcp -m multiport --dports 80,443 -j ACCEPT
sudo iptables -A FORWARD -s 192.168.125.0/24 -d hdfcbank.com,www.hdfcbank.com,hdfc.bank.in,www.hdfc.bank.in -p tcp -m multiport --dports 80,443 -j ACCEPT
```

Log and block everything else, then enable NAT. Add these last.

```bash
sudo iptables -A FORWARD -m limit --limit 5/min -j LOG --log-prefix "FW-DROP: "
sudo iptables -A FORWARD -j REJECT
sudo iptables -t nat -A POSTROUTING -s 192.168.125.0/24 -o ens33 -j MASQUERADE
```

**Step 4. Test** from both clients:

```bash
curl -I --max-time 8 https://www.python.org      # client 1 works, client 2 fails
curl -I --max-time 8 https://www.microsoft.com   # client 2 works, client 1 fails
curl -I --max-time 8 https://www.google.com      # both work
curl -I --max-time 8 https://www.youtube.com     # both fail
ping -c3 192.168.74.254                          # only client 1 works
```

If an allowed site fails, its address has changed: run that site's command again, using -I FORWARD 3 in place of -A FORWARD. Pages in a browser may look incomplete, because images and scripts come from other domains.

**Screenshots to capture**

1. `ip -br a` and `ip route` on the firewall and both clients.
2. The `commands as you typed them, and sudo iptables -S`.
3. `sudo iptables -L -v -n` and `sudo iptables -t nat -L -v -n`.
4. Allowed and blocked tests on client 1.
5. Allowed and blocked tests on client 2.
6. Ping succeeding on client 1 and failing on client 2.
7. `nslookup google.com 192.168.72.20` from a client.
8. `sudo journalctl -k | grep FW-DROP | tail`.

## Assignment 2: Port forwarding, attacks and fail2ban

Kali attacks only the firewall's WAN IP, and each attack is shown before and after its rule. Run floods only inside your own lab; on a bridged network they can disturb other machines.

**Step 1. Set up.** Give the firewall LAN 192.168.125.10 and the client 192.168.125.30 with gateway .10. Note the WAN IP from `ip -br a`; it is written as `WANIP` below. On the client:

```bash
sudo apt install -y openssh-server fail2ban
mkdir ~/site && cd ~/site
echo '<h1>Internal site on client</h1>' > index.html
python3 -m http.server 7000
```

**Step 2. Forward ports.** Type these on the firewall one by one:

```bash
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
```

From Kali, open `http://WANIP` and run `ssh user@WANIP`. The SSH prompt should show the client's hostname.

**Step 3. Scan** from Kali: `sudo nmap -sS -sV -p- WANIP`. Expect 22, 80 and 7000 to be open.

**Step 4. Ping flood.** On the firewall, open `htop` in one terminal and `sudo apt install -y nload && nload ens33` in another. Attack with `sudo hping3 --icmp --flood WANIP`, capture both, then stop with Ctrl+C. Add the limit rule and attack again:

```bash
sudo iptables -A INPUT -p icmp --icmp-type echo-request -m limit --limit 1/s --limit-burst 5 -j ACCEPT
sudo iptables -A INPUT -p icmp --icmp-type echo-request -j DROP
```

The DROP counter in `sudo iptables -L INPUT -v -n` should climb, and outgoing traffic should fall.

**Step 5. SYN flood.** Attack with `sudo hping3 -S -p 80 --flood WANIP`. On the client, show `ss -tn state syn-recv | wc -l`. Stop, add these rules, and attack again:

```bash
sudo iptables -I FORWARD 1 -i ens33 -d 192.168.125.30 -p tcp --dport 7000 --syn -m recent --name SYNF --set
sudo iptables -I FORWARD 2 -i ens33 -d 192.168.125.30 -p tcp --dport 7000 --syn -m recent --name SYNF --update --seconds 1 --hitcount 10 -j DROP
```

The rules match port 7000 because DNAT happens before the FORWARD chain. Do not add `--rand-source`, since `recent` counts per source address.

**Step 6. Limit new SSH connections** to 15 in 3 seconds:

```bash
sudo iptables -I FORWARD 1 -i ens33 -d 192.168.125.30 -p tcp --dport 22 --syn -m recent --name SSHC --set
sudo iptables -I FORWARD 2 -i ens33 -d 192.168.125.30 -p tcp --dport 22 --syn -m recent --name SSHC --update --seconds 3 --hitcount 16 -j DROP
```

Test from Kali: `for i in $(seq 1 25); do nc -z -v -w1 WANIP 22 & done; wait`

**Step 7. fail2ban** on the client. Create `/etc/fail2ban/jail.local`:

```ini
[sshd]
enabled = true
maxretry = 5
findtime = 4m
bantime = 3m
bantime.increment = true
bantime.multipliers = 1 2 4 8 16 32
```

Run `sudo systemctl restart fail2ban`. From Kali, type wrong passwords with `ssh user@WANIP`, or run `hydra -l user -P wrong.txt -t 4 ssh://WANIP`, where `wrong.txt` holds a few wrong passwords. Check with `sudo fail2ban-client status sshd`. Wait 3 minutes for the unban, then attack again: the second ban lasts 6 minutes.

**Screenshots to capture**

1. Addresses on firewall, client and Kali.
2. The web server running on port 7000.
3. `sudo iptables -t nat -L -v -n`.
4. Kali browser showing the site at the WAN IP.
5. SSH to the WAN IP landing on the client.
6. The nmap result.
7. Ping flood before the rule: hping3, htop and nload.
8. Ping limit rules, counters and resource use after.
9. SYN flood before and after, with the SYNF counters.
10. SSH loop result and the SSHC DROP counter.
11. `jail.local` and the failed logins.
12. Banned IP in the status output.
13. `sudo grep -E 'Ban|Unban' /var/log/fail2ban.log`, showing the 3 and 6 minute gaps.

## Assignment 3: Snort rules

Run Snort on one Ubuntu VM and generate the test traffic from that VM or from Kali.

**Step 1. Install:** `sudo apt update && sudo apt install -y snort`. When asked, give your interface and subnet. This guide uses Snort 2.9 syntax.

**Step 2. Add rules** to `/etc/snort/rules/local.rules`:

```
alert icmp any any -> 8.8.8.8 any (msg:"Ping to 8.8.8.8"; itype:8; sid:1000001; rev:1;)
alert udp any any -> any 53 (msg:"Facebook DNS lookup"; content:"|08|facebook|03|com|00|"; nocase; sid:1000002; rev:1;)
alert tcp any any -> any 443 (msg:"Facebook HTTPS access"; flow:to_server,established; content:"facebook.com"; nocase; sid:1000003; rev:1;)
alert udp any any -> any 53 (msg:"Instagram DNS lookup"; content:"|09|instagram|03|com|00|"; nocase; sid:1000004; rev:1;)
alert tcp any any -> any 443 (msg:"Instagram HTTPS access"; flow:to_server,established; content:"instagram.com"; nocase; sid:1000005; rev:1;)
alert icmp any any -> any any (msg:"ICMP larger than 128 bytes"; dsize:>128; sid:1000006; rev:1;)
alert icmp any any -> any any (msg:"ICMP TTL below 5"; ttl:<5; sid:1000007; rev:1;)
alert tcp any any -> $HOME_NET any (msg:"Port scan"; flags:S; detection_filter:track by_src, count 20, seconds 5; sid:1000008; rev:1;)
alert icmp any any -> $HOME_NET any (msg:"Ping flood"; itype:8; detection_filter:track by_src, count 100, seconds 1; sid:1000009; rev:1;)
```

The site rules match the domain name in DNS and in the HTTPS handshake, because the page itself is encrypted.

**Step 3. Check and run:**

```bash
sudo snort -T -c /etc/snort/snort.conf -i ens33
sudo snort -A console -q -k none -c /etc/snort/snort.conf -i ens33
```

**Step 4. Trigger each rule** from a second terminal. `SNORTIP` is the Snort VM's address.

| Rule | Test command | Run from |
| --- | --- | --- |
| Ping 8.8.8.8 | `ping -c3 8.8.8.8` | Snort VM |
| Facebook | `sudo resolvectl flush-caches; curl -I https://www.facebook.com` | Snort VM |
| Instagram | `curl -I https://www.instagram.com` | Snort VM |
| Large ICMP | `ping -c3 -s 200 SNORTIP` | Kali |
| Low TTL | `ping -c3 -t 4 SNORTIP` | Kali |
| Port scan | `sudo nmap -sS -p 1-1000 SNORTIP` | Kali |
| Ping flood | `sudo hping3 --icmp --flood SNORTIP` | Kali |

**Screenshots to capture**

1. `snort -V` and the interface address.
2. `local.rules`.
3. The successful `snort -T` output.
4. For each of the seven tests, the test command beside its alert (seven screenshots).

## Assignment 4: Nagios SSH monitoring with email alerts

Use two Ubuntu VMs with internet access: a Nagios server (`SERVERIP`) and a Linux client (`CLIENTIP`). The server calls your script on the client through NRPE.

**Step 1. Client:**

```bash
sudo apt update
sudo apt install -y openssh-server nagios-nrpe-server monitoring-plugins
sudo nano /usr/lib/nagios/plugins/check_ssh_service.sh
```

```bash
#!/bin/bash
if systemctl is-active --quiet ssh; then
  echo "OK - SSH is running"; exit 0
else
  echo "CRITICAL - SSH is DOWN"; exit 2
fi
```

In `/etc/nagios/nrpe.cfg`, set `allowed_hosts=127.0.0.1,SERVERIP` and add `command[check_ssh_service]=/usr/lib/nagios/plugins/check_ssh_service.sh`. Then:

```bash
sudo chmod +x /usr/lib/nagios/plugins/check_ssh_service.sh
sudo systemctl restart nagios-nrpe-server
```

**Step 2. Server:**

```bash
sudo apt update
sudo apt install -y nagios4 nagios-nrpe-plugin monitoring-plugins msmtp msmtp-mta bsd-mailx
sudo a2enmod rewrite cgi auth_digest
sudo htdigest -c /etc/nagios4/hdigest.users Nagios4 nagiosadmin
sudo systemctl restart apache2
```

**Step 3. Set up email.** Create `/etc/msmtprc` using a Gmail app password:

```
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
```

```bash
sudo chown root:msmtp /etc/msmtprc && sudo chmod 640 /etc/msmtprc
sudo usermod -aG msmtp nagios
echo test | sudo -u nagios mail -s "Nagios test" admin@example.com
```

Set the administrator's address in the `email` line of `/etc/nagios4/objects/contacts.cfg`.

**Step 4. Add the client** in `/etc/nagios4/conf.d/client.cfg`:

```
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
```

```bash
sudo nagios4 -v /etc/nagios4/nagios.cfg
sudo systemctl restart nagios4
```

Open `http://SERVERIP/nagios4`. If access is denied, allow your network in `/etc/apache2/conf-enabled/nagios4-cgi.conf`.

**Step 5. Test.** On the client, run `sudo systemctl stop ssh.socket ssh`. After about 3 minutes the service turns CRITICAL and the email arrives. Then run `sudo systemctl start ssh` to get the recovery email.

**Screenshots to capture**

1. The script and the NRPE configuration.
2. `/usr/lib/nagios/plugins/check_nrpe -H CLIENTIP -c check_ssh_service` run on the server.
3. `client.cfg` and the contact entry.
4. The `nagios4 -v` result with zero errors.
5. Web UI with the host UP and SSH OK.
6. SSH being stopped on the client.
7. Web UI showing CRITICAL.
8. The alert email.
9. The recovery status and email.
10. `sudo grep NOTIFICATION /var/log/nagios4/nagios.log`.

## Assignment 5: OpenVPN with certificates and split tunnel

The outside client reaches the internal website only through the VPN, while its internet traffic keeps its normal route. Use the VPN server (bridged WAN, LAN .10), an internal web server (.30) and a client on the bridged side.

**Step 1. Internal website** on .30, with gateway .10: `sudo apt install -y apache2`, then `echo '<h1>Internal website</h1>' | sudo tee /var/www/html/index.html`.

**Step 2. Create certificates** on the VPN server:

```bash
sudo apt update && sudo apt install -y openvpn easy-rsa
make-cadir ~/ca && cd ~/ca
./easyrsa init-pki
./easyrsa build-ca nopass
./easyrsa build-server-full server nopass
./easyrsa build-client-full client1 nopass
./easyrsa gen-dh
openvpn --genkey secret ta.key
sudo cp pki/ca.crt pki/issued/server.crt pki/private/server.key pki/dh.pem ta.key /etc/openvpn/server/
```

**Step 3. Create** `/etc/openvpn/server/server.conf`:

```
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
```

There is no `redirect-gateway` line. That is what makes it a split tunnel.

**Step 4. Start it and allow routing:**

```bash
sudo systemctl enable --now openvpn-server@server
sudo sysctl -w net.ipv4.ip_forward=1
sudo iptables -F; sudo iptables -t nat -F
sudo iptables -P FORWARD DROP
sudo iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A FORWARD -i tun0 -o ens34 -d 192.168.125.30 -p tcp --dport 80 -j ACCEPT
sudo iptables -t nat -A POSTROUTING -s 10.8.0.0/24 -o ens34 -j MASQUERADE
```

**Step 5. Build the client profile** (replace `WANIP`):

```bash
cd ~/ca
nano client1.ovpn
```

Type these lines in the file:

```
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
```

Collect the certificate files next to the profile, then copy all five files to the client:

```bash
cp pki/ca.crt .
cp pki/issued/client1.crt .
cp pki/private/client1.key .
scp client1.ovpn ca.crt client1.crt client1.key ta.key user@CLIENT:~/
```

**Step 6. Test** on the client. Copy the file with `scp`. Before connecting, run `curl --max-time 5 http://192.168.125.30` (it should fail), `ip route` and `curl ifconfig.me`. Then:

```bash
sudo openvpn --config client1.ovpn
# in a second terminal
ip route
curl http://192.168.125.30
curl ifconfig.me
traceroute -n 8.8.8.8
```

The default route and public IP should be unchanged. Only 192.168.125.0/24 and 10.8.0.0/24 go through `tun0`. The client must not already sit on a 192.168.125.x network.

**Screenshots to capture**

1. The internal website running on .30.
2. Certificate generation and `ls pki/issued`.
3. `server.conf` and `systemctl status openvpn-server@server`.
4. `ip -br a` on the server showing `tun0`, plus the iptables rules.
5. The client profile and ls of the certificate files.
6. The website failing before the VPN, with the route table.
7. `Initialization Sequence Completed` on the client.
8. The website opening through the VPN.
9. The route table after connecting.
10. `traceroute` and `curl ifconfig.me` proving the split tunnel.
11. Server log showing client1: `sudo journalctl -u openvpn-server@server | grep client1`.
