# JZ Capital
![JZ Capital Network Topology](./image.png)
JZ Capital is a Cisco Packet Tracer lab for a two-branch financial network. The two branches share DNS and email over a site-to-site IPsec VPN. A Cisco ASA separates the bank's web server from the branch LANs. A third network, C1, acts as an external test site for NAT and web access.

**[Download the Packet Tracer lab](./JZ-Capital.pkt)** · Cisco Packet Tracer 8.2.2 · 4 routers · 11 switches · 1 firewall · 10 servers

## Try the lab

1. Open the file in Packet Tracer and let the switch links settle.
2. On `PC3(1)` in B2, open **Desktop → Command Prompt**. Run `ipconfig /all` and then `ping 200.100.110.1` to check the local gateway.
3. On `C1-PC`, open **Desktop → Web Browser**. Visit `http://jzcapital.com` inside the simulator to open the JZ Capital portal. If the name fails, test `http://10.30.30.10` to check web access separately from DNS.
4. Use the tests below to distinguish a successful connection from one that follows the intended security policy.

All credentials are public training values. Keep the lab isolated in Packet Tracer. Some simulated addresses overlap public IPv4 space. Use only dummy data in the banking portal.

| Access | Username | Demo value |
| --- | --- | --- |
| B1-RTR and B2-RTR console | Password only | `LabAccess82` |
| Branch router SSH | `labuser` | `LabAccess82` |
| Privileged EXEC on all four routers | `enable` command | `LabEnable82` |
| VPN pre-shared key | Both peers | `PTDemoVPN82Only` |

<details>
<summary>Service accounts for the isolated lab</summary>

| Service | Account | Demo password |
| --- | --- | --- |
| Mail on PC5 and PC7(1) | `branch1` and `branch2` | `LabMail82` |
| FTP on servers with FTP enabled | `labftp` | `LabFtp82` |
| JZ Capital sample customers | `guest01` and `guest02` | `LabWeb82` |
| Secondary demo page | `demo` | `LabWeb82` |

The portal uses client-side sample accounts. Rendering and JavaScript support depend on the simulator. The multiuser and unused cellular fields contain `LabMulti82` and `LabCell82` respectively.

</details>

## JZ Capital inside Packet Tracer

| Lab name | Address | Where it resolves |
| --- | --- | --- |
| `jzcapital.com` and `www.jzcapital.com` | `10.30.30.10` | Branch DNS and C1 DNS |
| `mail.jzcapital.com` | `192.168.10.5` | Branch DNS only |

The mail clients use `branch1@jzcapital.com` on PC5 and `branch2@jzcapital.com` on PC7(1). These names and addresses belong to the simulation. Keep all browser and email tests inside the lab.

## Topology

```mermaid
flowchart TB
    ISP(["ISP router"])
    ISP --- B1["B1-RTR · VPN peer"]
    ISP --- C1["C1-RTR"]
    ISP --- B2["B2-RTR · VPN peer"]
    B1 --- CORE1["B1 core switch"]
    B1 --- ASA["B1-FW · ASA 5506-X"]
    C1 --- SW["C1 switch"]
    B2 --- CORE2["B2 core switch"]
    CORE1 --- LAN1["3 floors + server switch"]
    ASA --- WEB["JZ Capital web server"]
    SW --- EXT["Client, web and DNS"]
    CORE2 --- LAN2["3 floors + server switch"]
    classDef routers fill:#123047,stroke:#123047,color:#ffffff
    classDef zone fill:#e3f5f0,stroke:#22816d,color:#103f39
    class B1,B2,ISP routers
    class ASA,WEB zone
```

The branch routers terminate 802.1Q trunks and route between VLANs. Each floor switch uses sticky MAC learning on its PC and printer ports. DHCP runs locally at each branch. B2 clients use the DNS server at B1, which makes a DNS lookup a useful test of the VPN.

Four Cisco 2911 routers connect the sites. Each bank branch has eight PC and printer pairs across three floors, with Catalyst 2960-24TT switches at the access and core layers. One ASA 5506-X connects B1-RTR to the web server at `10.30.30.10`.

| Network | Main branch B1 | Secondary branch B2 |
| --- | --- | --- |
| User VLANs 10, 20, 30, 40, 50, 60, 70 and 80 | Eight /24s with third octets 1 through 8 under `192.168.0.0/16` | Eight /24s with third octets 110 through 180 in steps of 10 under `200.100.0.0/16` |
| Server VLAN 100 | `192.168.10.0/24` | `200.100.20.0/24` |
| DHCP server | `192.168.10.2` | `200.100.20.2` |
| WAN interface | `100.50.10.2/30` | `100.50.10.6/30` |
| NTP and Syslog | `192.168.10.3` and `192.168.10.50` | `200.100.20.3` and `200.100.20.50` |

## Configuration changes

### Restoring DHCP on B2 VLAN 10

The PC and printer on B2-F1-SW had link-local addresses. The DHCP pool existed, but both clients had DHCP disabled and the VLAN 10 subinterface lacked a relay. The revised file enables DHCP on both endpoints and places the relay on the user VLAN. The DHCP server connects directly to VLAN 100.

```text
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 200.100.110.1 255.255.255.0
 ip helper-address 200.100.20.2
 ip nat inside
```

The saved simulation starts with `200.100.110.3` for Printer3(1) on Fa0/1 and `200.100.110.4` for PC3(1) on Fa0/2. These are initial lease entries. Renewals can change them. The pool spans `200.100.110.3` through `200.100.110.52`.

### Restricting connections from the DMZ

B1-FW applies the following ACL to traffic entering the firewall from the DMZ. The rules deny new connections from the DMZ subnet to either branch. The existing outside policy permits web access to the DMZ server. The global inspection policy includes ICMP for replies to permitted pings.

```text
access-list DMZ-IN extended deny ip 10.30.30.0 255.255.255.0 192.168.0.0 255.255.0.0
access-list DMZ-IN extended deny ip 10.30.30.0 255.255.255.0 200.100.0.0 255.255.0.0
access-list DMZ-IN extended permit ip any any
access-group DMZ-IN in interface DMZ
```

### Keeping the saved topology consistent

The B2 address labels and DHCP pool names follow the configured subinterfaces and floor switches. The server-room trunk at B1 uses the cabled Fa0/1 port. All 11 switches have matching running and startup configurations. The saved ping tests target the initial client leases.

## Verification

**File checks passed.** The revised file retained all 63 original objects, including four power devices, and 58 cable links. Static checks matched 32 branch clients to their DHCP pools, switch ports and VLANs. They also checked the two VPN selectors and the order and attachment of the ASA rules. The release removes the original credentials, CLI history, saved mail and recent local paths.

**Live tests are pending.** The table describes what to check in Packet Tracer. The expected results are separate from the static file checks.

| Test | Action inside Packet Tracer | Expected evidence |
| --- | --- | --- |
| DHCP | On PC3(1), use `ipconfig /release` and `ipconfig /renew` in a working copy. Review its IP settings. | An address in the VLAN 10 pool, gateway `200.100.110.1` and DNS server `192.168.10.2`. |
| VPN | Compare `show crypto ipsec sa` on both branch routers before and after pinging `192.168.10.2` from PC3(1). Repeat after negotiation. | The encapsulated and decapsulated packet counts increase on both peers. The ISP also has static routes, so a ping alone cannot prove encryption. |
| NAT overload | Open `http://172.20.20.10` from a B1 PC. Run `show ip nat translations` on B1-RTR during the request. | The client address maps to the B1 WAN address. |
| DMZ web access | Open `http://www.jzcapital.com` on C1-PC. | C1 DNS returns `10.30.30.10` and the web server responds to HTTP. |
| DMZ isolation | From B1-WEB Server, start new pings to `192.168.10.2` and `200.100.20.2`. Check `show access-list` on B1-FW. | Both requests are blocked. Inspect the two deny entries or use Simulation Mode to locate the drop. |

Work on a copy when saving changes. Packet Tracer can store command history and local paths in the project file. Review any new save before sharing it.

## Cisco references

[DHCP relay on Cisco IOS](https://www.cisco.com/c/en/us/support/docs/ip/dynamic-address-allocation-resolution/27470-100.html) · [IPsec verification](https://www.cisco.com/c/en/us/td/docs/ios/12_2/security/command/reference/srfipsec.html) · [ASA access rules](https://www.cisco.com/c/en/us/td/docs/security/asa/asa92/configuration/firewall/asa-firewall-cli/access-rules.pdf)
