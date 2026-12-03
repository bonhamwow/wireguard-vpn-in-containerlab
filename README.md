# wireguard-vpn-in-containerlab
## Obective:
The objective of this lab is to design, deploy, and verify a Hub-and-Spoke WireGuard VPN using Containerlab. Unlike a simple point-to-point tunnel between two sites, enterprise networks frequently connect multiple remote branch offices (Branch East and Branch West) back to a central headquarters gateway (hq-gw) across an untrusted public internet transit router (isp).

The network matches the following topology:
```mermaid
graph TD
    subgraph HQ_LAN ["HQ Private LAN (10.10.0.0/24)"]
        HQServer["<b>hq-server</b><br/>Alpine Linux<br/>eth1: 10.10.0.100/24<br/>GW: 10.10.0.1<br/><i>Intranet API: HTTP :8080</i>"]
    end

    subgraph HQ_GW ["Central Hub Gateway"]
        Hub["<b>hq-gw</b><br/>Alpine + wireguard-tools<br/>eth1: 10.10.0.1/24 (LAN)<br/>eth2: 192.0.2.2/24 (WAN)<br/>wg0: 172.31.0.1/24 (Hub UDP :51820)"]
    end

    subgraph Public_ISP ["Untrusted Public ISP Transit"]
        ISP["<b>isp</b><br/>Alpine Linux Router<br/>eth1: 192.0.2.1/24<br/>eth2: 198.51.100.1/24<br/>eth3: 203.0.113.1/24<br/><i>No Private Routes</i>"]
    end

    subgraph Spoke_East ["Branch East Gateway & LAN (10.20.0.0/24)"]
        GW_East["<b>branch-east</b><br/>Alpine + wireguard-tools<br/>eth2: 198.51.100.2/24 (WAN)<br/>eth1: 10.20.0.1/24 (LAN)<br/>wg0: 172.31.0.2/24"]
        HostEast["<b>host-east</b><br/>Alpine Linux<br/>eth1: 10.20.0.10/24<br/>GW: 10.20.0.1"]
    end

    subgraph Spoke_West ["Branch West Gateway & LAN (10.30.0.0/24)"]
        GW_West["<b>branch-west</b><br/>Alpine + wireguard-tools<br/>eth2: 203.0.113.2/24 (WAN)<br/>eth1: 10.30.0.1/24 (LAN)<br/>wg0: 172.31.0.3/24"]
        HostWest["<b>host-west</b><br/>Alpine Linux<br/>eth1: 10.30.0.10/24<br/>GW: 10.30.0.1"]
    end

    HQServer <==>|"eth1 <---> eth1"| Hub
    Hub <==>|"eth2 <---> eth1"| ISP
    ISP <==>|"eth2 <---> eth2"| GW_East
    ISP <==>|"eth3 <---> eth2"| GW_West
    GW_East <==>|"eth1 <---> eth1"| HostEast
    GW_West <==>|"eth1 <---> eth1"| HostWest

    Hub <-.->|"<b>Spoke 1 Tunnel (UDP :51820)</b><br/>172.31.0.1 <===> 172.31.0.2"| GW_East
    Hub <-.->|"<b>Spoke 2 Tunnel (UDP :51820)</b><br/>172.31.0.1 <===> 172.31.0.3"| GW_West

    style HQ_LAN fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#f8fafc
    style HQ_GW fill:#312e81,stroke:#818cf8,stroke-width:2px,color:#f8fafc
    style Public_ISP fill:#3f1d2e,stroke:#f43f5e,stroke-width:2px,color:#f8fafc
    style Spoke_East fill:#1e293b,stroke:#34d399,stroke-width:2px,color:#f8fafc
    style Spoke_West fill:#1e293b,stroke:#fbbf24,stroke-width:2px,color:#f8fafc
```

---
## Requirements to Demo this Lab
This lab was created inside Containerlabs and is meant to be run within Linux or WSL. The YAML file and config files are available from the repository.

**Host Prerequisite:** Ensure the `wireguard` kernel module is loaded on your Containerlab host machine prior to deployment (`sudo modprobe wireguard`).

# Running the Lab
## Deploying the Lab
Open Containerlabs and navigate to the downloaded YAML file, then run the following command:
```
sudo containerlab deploy -t lab.clab.yml
```
## Lab Validation & Testing Log

Create the `keys` directory first (`mkdir -p keys`) and deploy with `--reconfigure` (`sudo containerlab deploy -t lab.clab.yml --reconfigure`), then execute the following 5 evaluation commands against your deployed Containerlab topology and verify that your output matches the expected results.

### Test 1: Multi-Peer Hub Handshake Verification (`hq-gw`)
Verify that the central Hub (`hq-gw`) has a single active `wg0` interface on UDP port `51820` with **two** distinct authenticated peers (`branch-east` and `branch-west`) showing recent cryptographic handshakes and non-zero received byte counters.

```bash
docker exec -it clab-wg-hub-spoke-hq-gw wg show
```
* **Expected Output:** Displays `interface: wg0` on `listening port: 51820` with two separate `peer:` blocks—one for `198.51.100.2:51820` (`allowed ips: 172.31.0.2/32, 10.20.0.0/24`) and one for `203.0.113.2:51820` (`allowed ips: 172.31.0.3/32, 10.30.0.0/24`)—both reporting a `latest handshake` timestamp and non-zero `received` transfer bytes.

### Test 2: Spoke-to-Hub Application Access (`host-east` to `hq-server`)
Verify that a client in Branch East (`10.20.0.10`) can retrieve the internal HTTP status payload hosted at HQ (`10.10.0.100:8080`) over the encrypted tunnel.

```bash
docker exec -it clab-wg-hub-spoke-host-east curl -i -s http://10.10.0.100:8080/status.json
```
* **Expected Output:** `HTTP/1.0 200 OK` response containing `{"hub":"hq-server","vpn":"operational"}`.

### Test 3: Hub-and-Spoke Inter-Branch Routing (`host-east` to `host-west`)
Verify that traffic from Branch East (`10.20.0.10`) to Branch West (`10.30.0.10`) is routed into the WireGuard overlay, decrypted by `hq-gw`, re-encrypted toward `branch-west`, and delivered successfully.

```bash
docker exec -it clab-wg-hub-spoke-host-east ping -c 4 10.30.0.10
```
* **Expected Output:** `4 packets transmitted, 4 packets received, 0% packet loss`

### Test 4: Tunnel Overlay Hop Verification (`traceroute` Across VPN)
Verify that packets traveling from `host-west` (`10.30.0.10`) to `hq-server` (`10.10.0.100`) traverse the WireGuard tunnel IP (`172.31.0.1`) rather than exposing public ISP router hops (`192.0.2.1` / `203.0.113.1`).

```bash
docker exec -it clab-wg-hub-spoke-host-west traceroute -n -w 1 10.10.0.100
```
* **Expected Output:** Shows 3 hops: `10.30.0.1` (`branch-west`), `172.31.0.1` (`hq-gw` tunnel interface), and `10.10.0.100` (`hq-server`), with **zero** public ISP IP addresses visible.

### Test 5: Cryptokey Routing Isolation (`AllowedIPs` Spoof Drop Test)
Verify that `hq-gw` enforces strict source-IP validation via `AllowedIPs` by dropping packets sourced from an unauthorized subnet (`10.99.0.10/24`) injected on `host-west`.

```bash
docker exec -it clab-wg-hub-spoke-host-west sh -c "ip addr add 10.99.0.10/24 dev eth1 && ping -c 2 -W 1 -I 10.99.0.10 10.10.0.100"
```
* **Expected Output:** `2 packets transmitted, 0 packets received, 100% packet loss`


## Destroying the Lab
Once you've finished with the lab, run the following command to destroy and clean-up:
```
sudo containerlab destroy -t lab.clab.yml
```
