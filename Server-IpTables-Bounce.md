If you want to host your services on port 80, linux normally requires elevated privileges to start the service.  We dont really want to start Gulp as elevated privs (sudo), this has WAY too many implications.  So instead just bounce them, if you have iptables. 

To bounce an iptables rule like this
    ` iptables -t nat -I OUTPUT -p tcp -d 127.0.0.1 --dport 80 -j REDIRECT --to-ports 8080`

You can reset your iptables (at your own peril) like this on Arch
`# iptables -F`

`# iptables -X`

`# iptables -t nat -F`

`# iptables -t nat -X`

`# iptables -t mangle -F`

`# iptables -t mangle -X`

`# iptables -t raw -F`

`# iptables -t raw -X`

`# iptables -t security -F`
`# iptables -t security -X`
`# iptables -P INPUT ACCEPT`
`# iptables -P FORWARD ACCEPT`
`# iptables -P OUTPUT ACCEPT`