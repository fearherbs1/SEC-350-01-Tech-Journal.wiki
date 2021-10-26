# FW01
```
firewall {
    all-ping enable
    broadcast-ping disable
    config-trap disable
    ipv6-receive-redirects disable
    ipv6-src-route disable
    ip-src-route disable
    log-martians enable
    name DMZ-to-LAN {
        default-action drop
        enable-default-log
        rule 1 {
            action accept
            state {
                established enable
            }
        }
        rule 10 {
            action accept
            destination {
                address 172.16.200.10
                port 514
            }
            protocol udp
        }
        rule 20 {
            action accept
            destination {
                address 172.16.200.11
                port 53
            }
            protocol udp
        }
    }
    name DMZ-to-WAN {
        default-action drop
        enable-default-log
        rule 1 {
            action accept
            state {
                established enable
            }
        }
        rule 10 {
            action accept
            destination {
                port 123
            }
            protocol udp
            source {
                address 172.16.50.3
            }
        }
        rule 20 {
            action accept
            description "Proxy Outbound"
            protocol tcp
            source {
                address 172.16.50.4
            }
        }
    }
    name LAN-to-DMZ {
        default-action drop
        enable-default-log
        rule 20 {
            action accept
            destination {
                address 172.16.50.3
                port 80
            }
            protocol tcp
        }
        rule 30 {
            action accept
            destination {
                address 172.16.50.4
                port 3128
            }
            protocol tcp
        }
        rule 40 {
            action accept
            protocol udp
            source {
                address 172.16.200.11
                port 53
            }
        }
    }
    name LAN-to-WAN {
        default-action drop
        enable-default-log
        rule 1 {
            action accept
            state {
                established enable
            }
        }
    }
    name WAN-to-DMZ {
        default-action drop
        enable-default-log
        rule 1 {
            action accept
            state {
                established enable
            }
        }
        rule 10 {
            action accept
            description "Allow WAN Access to WEB01 http"
            destination {
                address 172.16.50.3
                port 80
            }
            protocol tcp
        }
    }
    name WAN-to-LAN {
        default-action drop
        enable-default-log
        rule 1 {
            action accept
            state {
                established enable
            }
        }
    }
    receive-redirects disable
    send-redirects enable
    source-validation disable
    syn-cookies enable
    twa-hazards-protection disable
}
interfaces {
    ethernet eth0 {
        address 10.0.17.129/24
        description sec350-wan
        hw-id 00:50:56:b3:35:96
    }
    ethernet eth1 {
        address 172.16.50.2/29
        description dmz-thomas
        hw-id 00:50:56:b3:0f:62
    }
    ethernet eth2 {
        address 172.16.150.2/24
        description lan-thomas
        hw-id 00:50:56:b3:52:5a
    }
    loopback lo {
    }
}
nat {
    destination {
        rule 10 {
            description "Port Forward: HTTP to web01"
            destination {
                port 80
            }
            inbound-interface eth0
            protocol tcp
            translation {
                address 172.16.50.3
            }
        }
    }
    source {
        rule 10 {
            description "NAT FROM DMZ TO WAN"
            outbound-interface eth0
            source {
                address 172.16.50.0/29
            }
            translation {
                address masquerade
            }
        }
        rule 15 {
            description "nat from lan to wan"
            outbound-interface eth0
            source {
                address 172.16.150.0/24
            }
            translation {
                address masquerade
            }
        }
    }
}
protocols {
    static {
        route 0.0.0.0/0 {
            next-hop 10.0.17.2 {
            }
        }
        route 172.16.200.0/28 {
            next-hop 172.16.150.3 {
            }
        }
    }
}
service {
    dns {
        forwarding {
            allow-from 172.16.50.0/29
            allow-from 172.16.150.0/24
            domain sec350.local {
                server 172.16.200.11
            }
            listen-address 172.16.50.2
            listen-address 172.16.150.2
        }
    }
    ssh {
        listen-address 0.0.0.0
    }
}
system {
    config-management {
        commit-revisions 100
    }
    console {
        device ttyS0 {
            speed 115200
        }
    }
    host-name fw01-thomas
    login {
        user vyos {
            authentication {
                encrypted-password $6$drWkkkfJKfWQRfqu$W/ydrMmRehra8NAe5WX55hL/UHEJqS.tdgsbpWKj72Z9ZtSqBK5UK0tdqabQsrzn9Y6vwU9FwOckb7B0.qAAK/
            }
        }
    }
    name-server 10.0.17.2
    ntp {
        server 0.pool.ntp.org {
        }
        server 1.pool.ntp.org {
        }
        server 2.pool.ntp.org {
        }
    }
    syslog {
        global {
            facility all {
                level info
            }
            facility protocols {
                level debug
            }
        }
        host 172.16.50.5 {
            facility authpriv {
                level info
            }
        }
        host 172.16.200.10 {
            facility authpriv {
                level info
            }
            facility kern {
                level debug
            }
        }
    }
}
zone-policy {
    zone DMZ {
        default-action drop
        from LAN {
            firewall {
                name LAN-to-DMZ
            }
        }
        from WAN {
            firewall {
                name WAN-to-DMZ
            }
        }
        interface eth1
    }
    zone LAN {
        default-action drop
        from DMZ {
            firewall {
                name DMZ-to-LAN
            }
        }
        from WAN {
            firewall {
                name WAN-to-LAN
            }
        }
        interface eth2
    }
    zone WAN {
        default-action drop
        from DMZ {
            firewall {
                name DMZ-to-WAN
            }
        }
        from LAN {
            firewall {
                name LAN-to-WAN
            }
        }
        interface eth0
    }
}


// Warning: Do not remove the following line.
// vyos-config-version: "bgp@1:broadcast-relay@1:cluster@1:config-management@1:conntrack@2:conntrack-sync@2:dhcp-relay@2:dhcp-server@5:dhcpv6-server@1:dns-forwarding@3:firewall@5:https@2:interfaces@20:ipoe-server@1:ipsec@5:isis@1:l2tp@3:lldp@1:mdns@1:nat@5:nat66@1:ntp@1:pppoe-server@5:pptp@2:qos@1:quagga@9:rpki@1:salt@1:snmp@2:ssh@2:sstp@3:system@21:vrf@2:vrrp@2:vyos-accel-ppp@2:wanloadbalance@3:webproxy@2:zone-policy@1"
// Release version: 1.4-rolling-202105272145
```


# fw-management

```
firewall {
    all-ping enable
    broadcast-ping disable
    config-trap disable
    ipv6-receive-redirects disable
    ipv6-src-route disable
    ip-src-route disable
    log-martians enable
    name LAN-to-MGMNT {
        default-action drop
        enable-default-log
        rule 1 {
            action accept
            state {
                established enable
            }
        }
        rule 10 {
            action accept
            destination {
                address 172.16.200.10
                port 514
            }
            protocol udp
        }
        rule 20 {
            action accept
            destination {
                address 172.16.200.10
            }
            protocol icmp
        }
        rule 30 {
            action accept
            destination {
                address 172.16.200.11
                port 53
            }
            protocol udp
        }
    }
    name MGMNT-to-LAN {
        default-action drop
        enable-default-log
        rule 1 {
            action accept
        }
    }
    receive-redirects disable
    send-redirects enable
    source-validation disable
    syn-cookies enable
    twa-hazards-protection disable
}
interfaces {
    ethernet eth0 {
        address 172.16.150.3/24
        description Thomas-LAN
        hw-id 00:50:56:b3:03:9e
    }
    ethernet eth1 {
        address 172.16.200.2/28
        description Thomas-MGMNT
        hw-id 00:50:56:b3:c4:e5
    }
    loopback lo {
    }
}
nat {
    source {
        rule 10 {
            description "mgmnt to lan nat"
            outbound-interface eth0
            source {
                address 172.16.200.0/28
            }
            translation {
                address masquerade
            }
        }
    }
}
protocols {
    static {
        route 0.0.0.0/0 {
            next-hop 172.16.150.2 {
            }
        }
    }
}
service {
    dns {
        forwarding {
            allow-from 172.16.200.0/28
            domain sec350.local {
                server 172.16.200.11
            }
            listen-address 172.16.200.2
        }
    }
    ssh {
        listen-address 0.0.0.0
    }
}
system {
    config-management {
        commit-revisions 100
    }
    console {
        device ttyS0 {
            speed 115200
        }
    }
    host-name fw-mgmt01-thomas
    login {
        user vyos {
            authentication {
                encrypted-password $6$/IQbV7inX7G9e8iQ$uEQWeJuQU9eLzvpH5ksejl41j7onMptrg.IvFkmkFodSTH3JyO9XXp/rVpLwRsUH50vnvL8ltQ5WyWb8tseVz.
            }
        }
    }
    name-server 172.16.150.2
    ntp {
        server 0.pool.ntp.org {
        }
        server 1.pool.ntp.org {
        }
        server 2.pool.ntp.org {
        }
    }
    syslog {
        global {
            facility all {
                level info
            }
            facility protocols {
                level debug
            }
        }
        host 172.16.200.10 {
            facility authpriv {
                level info
            }
            facility kern {
                level debug
            }
        }
    }
}
zone-policy {
    zone LAN {
        default-action drop
        from MGMNT {
            firewall {
                name MGMNT-to-LAN
            }
        }
        interface eth0
    }
    zone MGMNT {
        default-action drop
        from LAN {
            firewall {
                name LAN-to-MGMNT
            }
        }
        interface eth1
    }
}


// Warning: Do not remove the following line.
// vyos-config-version: "bgp@1:broadcast-relay@1:cluster@1:config-management@1:conntrack@2:conntrack-sync@2:dhcp-relay@2:dhcp-server@5:dhcpv6-server@1:dns-forwarding@3:firewall@5:https@2:interfaces@20:ipoe-server@1:ipsec@5:isis@1:l2tp@3:lldp@1:mdns@1:nat@5:nat66@1:ntp@1:pppoe-server@5:pptp@2:qos@1:quagga@9:rpki@1:salt@1:snmp@2:ssh@2:sstp@3:system@21:vrf@2:vrrp@2:vyos-accel-ppp@2:wanloadbalance@3:webproxy@2:zone-policy@1"
// Release version: 1.4-rolling-202105272145
```