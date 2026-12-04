# OCUDU-SkyLink

![3GPP Rel-17 NTN](https://img.shields.io/badge/3GPP-Rel--17%20NTN-blue)
![RAN Stack](https://img.shields.io/badge/RAN-OCUDU%20%2B%20srsRAN-green)
![Core](https://img.shields.io/badge/Core-Open5GS%205G%20SA-orange)

OCUDU-SkyLink is a 5G Standalone (SA) Space-Terrestrial Multi-Connectivity (MR-DC) testbed combining an extended OCUDU RAN stack with a dual-path srsRAN 4G UE (`srsue`) and Open5GS.

It runs a split CU-CP / CU-UP connected to two Distributed Units (`DU1` on Band n3 and `DU2` on Band n2) so a single UE session can split, switch, or duplicate traffic across terrestrial and LEO satellite paths. Satellite topology, Inter-Satellite Link (ISL) delays, Rel-17 NTN timing, and PDCP traffic steering are all controlled directly from YAML files (`cu_cp.yml`, `cu_up.yml`, `du1.yml`, `du2.yml`, and `mr-dc.yml`) without editing source code.

## Architecture

```text
project/
  ocudu/           OCUDU 5G SA gNB stack (cu_cp, cu_up, du) with NTN/ISL YAML parsing,
                   native C++ ISL delay on F1-C/F1-U (apps/helpers/isl_delay_gateway.h),
                   automatic YAML-driven network namespacing (apps/helpers/auto_netns.h),
                   and mr-dc.yml PDCP policy watcher (lib/cu_up/adapters/mr_dc_policy.h)
  srsRAN_4G/       Dual-path srsUE with shared PDCP DRB linking and Rel-17 SIB19 decoder
  scenarios/       Pre-configured scenarios (scenario0..7), each containing:
                   cu_cp.yml, cu_up.yml, du1.yml, du2.yml, ue_mn.conf, ue_sn.conf, mr-dc.yml
  scripts/         Runtime helpers (run_scenario.py, auto_switch_controller.py,
                   cleanup.sh, open5gs-dbctl, etc.)
docs/              Detailed configuration guides
docker/            Dockerfile and container startup script (start-services.sh)
```

## Documentation

**Getting started**

- [`docs/scenarios.md`](docs/scenarios.md) — Included space-terrestrial scenarios (`scenario0`–`scenario7`)
- [`docs/custom_scenario.md`](docs/custom_scenario.md) — Running scenarios manually with IP network namespaces or loopback

**Configuration**

- [`docs/ntn_isl_topology.md`](docs/ntn_isl_topology.md) — Setting satellite IDs, ISLs, and ISL delays on spaceborne DUs (`du1.yml` / `du2.yml`) and CUs (`cu_cp.yml` / `cu_up.yml`)
- [`docs/mrdc_policy.md`](docs/mrdc_policy.md) — Configuring DL/UL traffic split and duplication rules in `mr-dc.yml`
- [`docs/addressing.md`](docs/addressing.md) — IPv4 addressing plan for namespaces, loopback aliases, and ZMQ ports
- [`docs/orbital_delays.md`](docs/orbital_delays.md) — ISL/orbital delay settings and optional low-level emulation utilities

## Features

- Disaggregated 5G SA Multi-Connectivity across Master Node `DU1` (Band n3) and Secondary Node `DU2` (Band n2)
- Eight ready-to-run scenarios covering all-ground, hybrid ground + LEO, and all-LEO deployments
- YAML-driven satellite configuration (satellite ID, ECEF coordinates, neighbor N/E/S/W ISLs, and microsecond F1-C/F1-U delays enforced directly in C++) on any spaceborne DU (`du1.yml`, `du2.yml`) or CU (`cu_cp.yml`, `cu_up.yml`)
- Live PDCP traffic steering in `mr-dc.yml` (reloaded every 500 ms) supporting duplication (`dup` / `-1`), primary-only (`1:0`), secondary-only (`0:1`), and weighted splits (`N:M`)
- Automatic Linux network setup from YAML: either isolated IP network namespaces (`10.20.0.x` / `10.53.0.x`) or host loopback (`127.0.x.x`)
- Automatic primary/secondary link failover via `auto_switch_controller.py` updating `mr-dc.yml`

## Installation option 1: Native Linux host

Use this option when running directly on a Linux machine with root access.

### Install build dependencies

```bash
sudo apt update
sudo apt install -y \
  ca-certificates \
  curl \
  gnupg \
  software-properties-common \
  build-essential \
  cmake \
  ninja-build \
  make \
  gcc \
  g++ \
  pkg-config \
  git \
  libzmq3-dev \
  libyaml-cpp-dev \
  libsctp-dev \
  libgtest-dev \
  libfftw3-dev \
  libmbedtls-dev \
  libboost-program-options-dev \
  libconfig++-dev \
  iproute2 \
  psmisc \
  iputils-ping \
  iperf3 \
  python3 \
  python3-pip \
  python3-yaml \
  python3-zmq \
  python3-numpy
```

### Install Open5GS

```bash
sudo add-apt-repository -y ppa:open5gs/latest
sudo apt update
sudo apt install -y open5gs
```

### Install MongoDB

```bash
sudo install -d -m 0755 /etc/apt/keyrings

curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc | \
  sudo gpg -o /etc/apt/keyrings/mongodb-server-8.0.gpg --dearmor

echo "deb [ arch=amd64,arm64 signed-by=/etc/apt/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" | \
  sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list > /dev/null

sudo apt update
sudo apt install -y mongodb-org
```

### Build OCUDU

Compile `ocucp`, `ocuup`, and `odu` from the repository root:

```bash
mkdir -p project/ocudu/build

cmake -S project/ocudu -B project/ocudu/build
cmake --build project/ocudu/build --target ocucp ocuup odu -j"$(nproc)"
```

### Build srsUE

Compile `srsue` from the repository root:

```bash
mkdir -p project/srsRAN_4G/build

cmake -S project/srsRAN_4G -B project/srsRAN_4G/build
cmake --build project/srsRAN_4G/build --target srsue -j"$(nproc)"
```

### Start MongoDB

Create persistent MongoDB directories inside the repository and start MongoDB:

```bash
mkdir -p mongodb/data mongodb/logs

mongod \
  --bind_ip_all \
  --dbpath "$(pwd)/mongodb/data" \
  --logpath "$(pwd)/mongodb/logs/mongod.log" \
  --fork
```

Data and logs are saved inside `mongodb/data` and `mongodb/logs` so subscribers persist between runs.

### Register Open5GS subscribers

Make the database helper executable and add the default MN and SN USIM entries:

```bash
chmod +x project/scripts/open5gs-dbctl

./project/scripts/open5gs-dbctl add \
  999700123456780 \
  00112233445566778899aabbccddeeff \
  63BFA50EE6523365FF14C1F45F88737D

./project/scripts/open5gs-dbctl add \
  999700123456781 \
  00112233445566778899aabbccddeeff \
  63BFA50EE6523365FF14C1F45F88737D
```

### Start Open5GS core

On a native Linux host with systemd, start the Open5GS services and check their status:

```bash
sudo systemctl start mongod
sudo systemctl start open5gs-amfd
sudo systemctl start open5gs-smfd
sudo systemctl start open5gs-upfd

sudo systemctl status open5gs-amfd open5gs-smfd open5gs-upfd mongod
```

### Network configuration

Bind Open5GS AMF/UPF to:

- `127.0.0.5` / `127.0.0.1` for Loopback scenarios
- `10.53.0.10` / `10.53.0.11` for IP Network Namespace + ISL scenarios

## Installation option 2: Docker

Use this option to run MongoDB and the Open5GS 5G SA core inside a container without installing them on your host. The container image already patches Open5GS (`amf.yaml` and `upf.yaml`) for both loopback and namespace scenarios.

### Build the Docker image

From the repository root:

```bash
docker build -f docker/Dockerfile -t ocudu .
```

The `-f docker/Dockerfile` option is required because the Dockerfile is in `docker/` while the build context is the repository root.

### Start the container

```bash
docker run -d \
  --name ocudu \
  --privileged \
  --network host \
  --mount type=bind,src="$(pwd)",dst=/workspace \
  -w /workspace \
  ocudu \
  /usr/local/bin/start-services.sh
```

Running `/usr/local/bin/start-services.sh` (the container's default command) automates all core and base network setup:

1. Adds the required loopback aliases (`10.53.0.10`, `10.53.0.11`, `127.0.0.5`, `127.0.10.1`–`3`, `127.0.20.1`–`2`).
2. Enables IPv4 forwarding, creates the UPF `ogstun` interface (`10.45.0.1/16`), and configures NAT (`iptables` `MASQUERADE`).
3. Starts MongoDB (`mongod`) with persistent storage under `mongodb/data` and `mongodb/logs`.
4. Seeds the two default test USIMs (`999700123456780` and `999700123456781`) using `project/scripts/open5gs-dbctl`.
5. Starts the full Open5GS 5G SA core in dependency order (`nrfd`, `scpd`, `ausfd`, `udmd`, `udrd`, `pcfd`, `bsfd`, `nssfd`, `amfd`, `smfd`, and `upfd`).

After the container starts, you only need to open a shell in it, build `ocucp`/`ocuup`/`odu` and `srsue` once (if they are not already built in your mounted workspace), and run a scenario.

### Open a shell in the container

```bash
docker exec -it -w /workspace ocudu bash
```

### Build OCUDU inside Docker

From `/workspace`, run:

```bash
mkdir -p project/ocudu/build

cmake -S project/ocudu -B project/ocudu/build
cmake --build project/ocudu/build --target ocucp ocuup odu -j"$(nproc)"
```

### Build srsUE inside Docker

From `/workspace`, run:

```bash
mkdir -p project/srsRAN_4G/build

cmake -S project/srsRAN_4G -B project/srsRAN_4G/build
cmake --build project/srsRAN_4G/build --target srsue -j"$(nproc)"
```

### Register additional subscribers inside Docker (optional)

`start-services.sh` already registers the two default test USIMs at startup. If you want to add custom IMSIs from `/workspace`:

```bash
chmod +x project/scripts/open5gs-dbctl

./project/scripts/open5gs-dbctl add \
  999700123456780 \
  00112233445566778899aabbccddeeff \
  63BFA50EE6523365FF14C1F45F88737D
```

### Check running services in Docker

```bash
ps aux | grep -E '[m]ongod|open5gs-(nrf|scp|ausf|udm|udr|pcf|bsf|nssf|amf|smf|upf)d'
ss -ltnp | grep 27017
```

### Docker networking note

Use `--privileged` and `--network host` because the scenarios create Linux network namespaces (`ip netns`), configure virtual interfaces and routing tables, and can apply `tc netem` link impairments.

*(If MongoDB or Open5GS are already running natively on the host, either stop those host services before using `--network host`, or omit `--network host` while keeping `--privileged` to run inside an isolated container network stack.)*

## Quick Start

All scenario commands below work identically with or without Docker:

- **Without Docker (Native Linux host)**: Run commands directly from the repository root (with host `mongod` and `open5gs-{amf,smf,upf}d` running).
- **With Docker**: Open a shell inside the container (`docker exec -it -w /workspace ocudu bash`) and run the same commands from `/workspace` (`sudo` is optional inside the container).

### Pre-configured scenarios

Each folder under `project/scenarios/` is a complete ready-to-run setup containing `cu_cp.yml`, `cu_up.yml`, `du1.yml`, `du2.yml`, `ue_mn.conf`, `ue_sn.conf`, and `mr-dc.yml`:

- **scenario0_cug_d1g_d2g** - Ground CU, Ground DU1, Ground DU2 
- **scenario1_cug_d1g_d2l** - Ground CU, Ground DU1, LEO DU2 (`SAT-DU-01`)
- **scenario2_cug_d1l_d2l** - Ground CU, LEO DU1, LEO DU2 (`SAT-DU-01`)
- **scenario3_cul_d1g_d2g** - LEO CU (`SAT-CU-01`), Ground DU1, Ground DU2 
- **scenario4_cul_d1l_d2l** - LEO CU (`SAT-CU-01`), LEO DU1, LEO DU2 (`SAT-DU-01`)
- **scenario5_cul_d1g_d2l** - LEO CU (`SAT-CU-01`), Ground DU1, LEO DU2 (`SAT-DU-01`)
- **scenario6_cug_dug_duleo_all_params** - Ground CU, Ground DU1, LEO DU2 full-parameter reference 
- **scenario7_cul_dug_duleo_all_params** - LEO CU, Ground DU1, LEO DU2 full-parameter reference 

### Using a pre-configured scenario

A pre-configured scenario lets you test an end-to-end 5G topology without writing any config files. Running `run_scenario.py` handles the full lifecycle in one command: it cleans up old processes, ensures the test subscribers exist, starts `ocucp`, `ocuup`, `odu` (DU1 and DU2), and `srsue`, waits for the UE to get a `10.45.0.x` IP address, pings the UPF gateway (`10.45.0.1`), prints a summary table (`CONNECTED` / avg RTT / `PASS` or `FAIL`), and tears everything down afterward (unless `--keep-alive` is passed).

```bash
# Baseline all-ground scenario (Loopback)
python3 project/scripts/run_scenario.py --scenario 0 --timeout 35 --ping-count 5

# All-LEO constellation (Loopback)
python3 project/scripts/run_scenario.py --scenario 4 --timeout 35 --ping-count 5

# Hybrid space-ground with IP network namespaces (DU2 ISL delay is enforced natively in C++)
python3 project/scripts/run_scenario.py --scenario 5 --feeder-delay 5ms --ratio 3:1
```

**Options:**

- `--scenario`: which scenario to run (`0`–`7`, scenario folder name, or `all`).
- `--timeout`: maximum seconds to wait for the UE PDU session to come up (default: `35`).
- `--ping-count`: number of ICMP ping packets sent to `10.45.0.1` to verify connectivity (default: `5`).
- `--ratio`: overrides `traffic_ratio` in the scenario's `mr-dc.yml` before launch (for example `1:0`, `0:1`, `3:1`, `1:1`, or `dup`).
- `--feeder-delay`: optional `tc netem` delay added on the satellite CU to host feeder link in namespace scenarios (default: `0ms`).
- `--isl-delay`: optional extra `tc netem` ISL delay in namespace scenarios (default: `0ms`; ISL delays in YAML are already enforced).
- `--keep-alive`: leaves `ocucp`, `ocuup`, `odu`, and `srsue` running after the ping test instead of tearing them down (for manual `iperf3`, ping, or live link-switching tests).

### Automatic link switching (failover)

**Why use it:** During a live session, the primary terrestrial path (`DU1`) can degrade or drop. `auto_switch_controller.py` keeps traffic flowing without restarting the UE by automatically shifting traffic onto the secondary path (`DU2`), and switching back once the primary path recovers.

**How it works:**

1. It sets `traffic_ratio` in `mr-dc.yml` to `1:0` (all traffic on `DU1`) and pings the UPF gateway (`10.45.0.1` inside `ue_mn`) every 2 seconds.
2. After 2 consecutive failed probes, it updates `traffic_ratio` in `mr-dc.yml` to `0:1` (`DU2`). CU-UP and `srsue` reload `mr-dc.yml` every 500 ms and move traffic onto `DU2` automatically.
3. After 2 consecutive successful probes, it restores `traffic_ratio` back to `1:0` (`DU1`).

Start a scenario in the background with `--keep-alive`, then launch the controller:

```bash
python3 project/scripts/run_scenario.py --scenario 5 --keep-alive
python3 project/scripts/auto_switch_controller.py --policy-file project/scenarios/scenario5_cul_d1g_d2l/mr-dc.yml
```

**Options:**

- `--policy-file`: path to the `mr-dc.yml` file watched by CU-UP and `srsue`.
- `--gateway`: target gateway IP pinged from `ue_mn` to test link health (default: `10.45.0.1`).
- `--interval`: time in seconds between health-check pings (default: `2`).

### Setting up with IP network namespaces (automatic from YAML)

Use this manual launch mode when you want to run the binaries yourself (instead of `run_scenario.py`) with **isolated per-node network stacks**—for example, `scenario5_cul_d1g_d2l` or any custom scenario using non-loopback `bind_addrs` (such as `10.20.0.x` or `10.53.0.x`).

**Why use IP namespaces:** Each node (`ns_sat_cu`, `ns_sat_du`, `ns_ground`) gets its own virtual interfaces and routing table, so you can inject per-link `tc netem` feeder-link delay, jitter, packet loss, or bandwidth limits and capture traffic per link without affecting the host stack. When the binaries start, `auto_netns.h` reads the YAML IPs and topology, creates the namespaces and `veth` links automatically, and moves each process into its own namespace.

```bash
SCEN=project/scenarios/scenario5_cul_d1g_d2l
sudo ./project/ocudu/build/apps/cu_cp/ocucp -c $SCEN/cu_cp.yml &
sudo ./project/ocudu/build/apps/cu_up/ocuup -c $SCEN/cu_up.yml &
sudo ./project/ocudu/build/apps/du/odu -c $SCEN/du1.yml --gnb_du_id 1 &
sudo ./project/ocudu/build/apps/du/odu -c $SCEN/du2.yml --gnb_du_id 2 &

# Wait ~5s for DU setup, then launch srsUE
sudo SRSUE_SN_CONFIG=$SCEN/ue_sn.conf ./project/srsRAN_4G/build/srsue/src/srsue $SCEN/ue_mn.conf
```

*(Optionally prefix the launch with `OCUDU_FEEDER_DELAY=5ms` to add `tc netem` feeder-link delay between `ns_sat_cu` and the host.)*

### Setting up with loopback

Use this manual launch mode when all RAN nodes communicate over host loopback aliases (`127.0.x.x`), as in `scenario0`–`4`, `6`, and `7`.

**Why use loopback:** It is the simplest, lowest-overhead way to run or debug scenarios manually when you only need native C++ ISL delays and MR-DC traffic steering without separate virtual links or `tc netem` feeder-link emulation. OCUDU automatically adds the required `lo` aliases and `ue_mn` namespace on startup.

```bash
SCEN=project/scenarios/scenario4_cul_d1l_d2l
sudo ./project/ocudu/build/apps/cu_cp/ocucp -c $SCEN/cu_cp.yml &
sudo ./project/ocudu/build/apps/cu_up/ocuup -c $SCEN/cu_up.yml &
sudo ./project/ocudu/build/apps/du/odu -c $SCEN/du1.yml --gnb_du_id 1 &
sudo ./project/ocudu/build/apps/du/odu -c $SCEN/du2.yml --gnb_du_id 2 &
sudo SRSUE_SN_CONFIG=$SCEN/ue_sn.conf ./project/srsRAN_4G/build/srsue/src/srsue $SCEN/ue_mn.conf
```

### Running traffic measurements

```bash
# Check UE TUN interface address (10.45.0.x)
sudo ip netns exec ue_mn ip addr show dev tun_srsue

# Ping UPF gateway
sudo ip netns exec ue_mn ping 10.45.0.1 -c 5

# Throughput test with iperf3 (add -R for downlink)
iperf3 -s -B 10.45.0.1 -i 1 &
sudo ip netns exec ue_mn iperf3 -c 10.45.0.1 -u -b 10M -t 20 -R

# Check ISL initialization and MR-DC policy logs
grep -E "SATELLITE TOPOLOGY|ISLs|MR-DC" /tmp/scenario5_cul_d1g_d2l_*.log /tmp/run_ue.log
```

### Teardown

```bash
sudo bash project/scripts/cleanup.sh
```

## Configuring NTN, ISLs, and `mr-dc.yml`

Everything in a scenario is controlled through its YAML files without modifying source code.

### 1. Spaceborne DU configuration (`du1.yml` / `du2.yml`)

Open the DU YAML file you want to place on a satellite (`du1.yml`, `du2.yml`, or both — leave `ntn` out on ground DUs). Inside the `cell_cfg` section, add the `ntn` block shown below:

```yaml
cell_cfg:
  ntn:
    sat_id: SAT-DU-01
    ISLs:
      N: SAT-CU-01
      N-Delay: 2000
      E: ''
      E-Delay: 0
      S: ''
      S-Delay: 0
      W: ''
      W-Delay: 0
    cell_specific_koffset: 14
    epoch_timestamp: '2026-01-01T00:00:00'
    ta_info:
      ta_common: 0
    ephemeris_info_ecef:
      pos_x: -28105880
      pos_y: 31509747
      pos_z: -1691895
      vel_x: 34
      vel_y: 9
      vel_z: -385
```

**Requirements:**
- **`sat_id` and `ISLs` peers:** `sat_id` names the satellite hosting this DU. Any non-empty neighbor in `ISLs` (`N`, `E`, `S`, `W`) must point to a **different** satellite ID (never the same `sat_id`). If a DU and CU sit on the same satellite or on the ground, leave the ISL peer as `''` and the delay as `0` — self-referencing ISLs are invalid and ignored by `odu`.
- **`cell_specific_koffset`:** Required whenever `ntn` is present inside `cell_cfg`, and must be at least `1` (`14` slots matches a 7 ms one-way LEO link at 15 kHz SCS).
- **`sib` and LEO HARQ settings:** When `ntn` is enabled on a DU, add a `sib` block inside `cell_cfg` with `sib_mapping` containing `19` (for SIB19 broadcast). For LEO links, the pre-configured scenarios also set `max_msg3_harq_retx: 0` inside `prach`, and `max_nof_harq_retxs: 0` inside `pdsch` and `pusch`.

**Why these settings are needed:**
- **`ISLs` delays (`N-Delay`, `E-Delay`, `S-Delay`, `W-Delay`):** Delays are given in microseconds. `odu` enforces the active one-way ISL delay directly in C++ across both F1-C and F1-U in **both Loopback and IP Namespace modes** (no `tc netem` script needed). In namespace mode, `auto_netns` also checks which nodes have an `ntn` block so it only creates direct virtual ISL links between two spaceborne nodes.
- **`cell_specific_koffset`:** Shifts UE uplink timing grants to account for the long satellite propagation delay.
- **`ephemeris_info_ecef`, `epoch_timestamp`, `ta_info`, and SIB19:** Supply satellite orbital position, velocity, and timing assistance so an NTN-capable UE can synchronize to the moving cell.
- **`rx_offset` (inside `device_args` under `ru_sdr`):** Shifts the ZMQ baseband stream in samples to emulate slant propagation delay (`161280` samples = 7 ms at 23.04 Msps).


### 2. Spaceborne CU configuration (`cu_cp.yml` and `cu_up.yml`)

When the CU runs onboard a satellite, add a matching top-level `ntn` block in both `cu_cp.yml` and `cu_up.yml` (with the CU satellite's own `sat_id`, `ephemeris_info_ecef`, and `ISLs` pointing to the peer DU satellite, such as `sat_id: SAT-CU-01`, `S: SAT-DU-01`, `S-Delay: 2000`). Omit `ntn` on ground CUs.

### 3. Traffic splitting and duplication in `mr-dc.yml`

Each scenario folder has its own `mr-dc.yml` controlling both Downlink (CU-UP) and Uplink (UE) PDCP routing. Inside `ue-imei`, under your UE's IMEI, set `traffic_ratio` inside the `DL` and `UL` sections (the files are polled every 500 ms so edits take effect live):

```yaml
ue-imei:
  '356938035643809':
    DL:
      traffic_ratio: '3:1'
    UL:
      traffic_ratio: '3:1'
  '353490069873319':
    DL:
      traffic_ratio: '3:1'
    UL:
      traffic_ratio: '3:1'
```

Supported `traffic_ratio` values:

| Mode | `traffic_ratio` | Behavior |
|---|---|---|
| Duplication | `"dup"` (or `"-1"`) | Duplicates every PDCP PDU across both `DU1` and `DU2` |
| Primary only | `"1:0"` | Routes all traffic over `DU1` |
| Secondary only | `"0:1"` | Routes all traffic over `DU2` |
| Weighted split | `"N:M"` | Routes `N` packets via `DU1` and `M` packets via `DU2` |

`auto_switch_controller.py` can also update `mr-dc.yml` automatically to fail over between `"1:0"` and `"0:1"` based on UPF gateway (`10.45.0.1`) reachability.

See [`docs/ntn_isl_topology.md`](docs/ntn_isl_topology.md) and [`docs/mrdc_policy.md`](docs/mrdc_policy.md) for full details.

## IPv4 Addressing

| Mode | Node / Link | Bind IPv4 | Peer IPv4 | Role |
|---|---|---|---|---|
| **Netns + ISL** | Open5GS Core (`default`) | `10.53.0.10` / `10.53.0.11` | `10.53.0.30` (`ns_sat_cu`) | AMF NG-C / UPF NG-U |
| **Netns + ISL** | `SAT-CU-01` (`ns_sat_cu`) | `10.53.0.30` / `10.20.0.10` | `10.53.0.20`, `10.20.0.20` | Feeder / ISL Hub (E1, F1) |
| **Netns + ISL** | Ground DU1 (`ns_ground`) | `10.53.0.20` | `10.20.0.10` / `10.53.0.1:2001` | MN F1 & ZMQ RF |
| **Netns + ISL** | `SAT-DU-01` (`ns_sat_du`) | `10.20.0.20` | `10.20.0.10` / `10.20.0.1:3001` | SN F1 (ISL) & ZMQ RF |
| **Loopback** | Open5GS Core (`lo`) | `127.0.0.5` / `127.0.0.1` | `127.0.0.1` (`CU`) | AMF / UPF NGAP & GTP-U |
| **Loopback** | `CU-CP` / `CU-UP` (`lo`) | `127.0.20.1` / `127.0.20.2` | Each other | E1AP |
| **Loopback** | `CU` <-> `DU1` / `DU2` (`lo`) | `127.0.10.1` | `127.0.10.2` / `127.0.10.3` | F1-C / F1-U |

See [`docs/addressing.md`](docs/addressing.md) for all interface and ZMQ port mappings.

## Configuration Reference

| Parameter | Where to set it | Description |
|---|---|---|
| `traffic_ratio` | Inside `ue-imei` -> IMEI -> `DL`/`UL` in `mr-dc.yml` | Live PDCP split/duplication policy (`dup`/`-1`, `1:0`, `0:1`, `N:M`) |
| `sat_id` | Inside `ntn` under `cell_cfg` (`du1.yml`/`du2.yml`), or top-level `ntn` (`cu_cp.yml`/`cu_up.yml`) | Satellite identifier logged at startup |
| `ISLs` | Inside `ntn` on `du1.yml`, `du2.yml`, `cu_cp.yml`, `cu_up.yml` | Neighbor satellite IDs (`N`, `E`, `S`, `W`, different from local `sat_id`) and delays (`N-Delay`, etc., in us) |
| `cell_specific_koffset` | Inside `ntn` under `cell_cfg` on `du1.yml` / `du2.yml` | Rel-17 NTN UL scheduling offset in slots (`14` default for LEO) |
| `ephemeris_info_ecef` | Inside `ntn` on `du1.yml`, `du2.yml`, `cu_cp.yml`, `cu_up.yml` | Satellite ECEF position and velocity vector |
| `rx_offset` | Inside `device_args` under `ru_sdr` on `du1.yml` / `du2.yml` | ZMQ baseband propagation delay in samples (`161280` = 7 ms at 23.04 Msps) |

## Verification

```bash
# Dry-run config validation
./project/ocudu/build/apps/cu_cp/ocucp -c project/scenarios/scenario5_cul_d1g_d2l/cu_cp.yml --dryrun
./project/ocudu/build/apps/du/odu -c project/scenarios/scenario5_cul_d1g_d2l/du2.yml --dryrun

# End-to-end scenario verification
python3 project/scripts/run_scenario.py --scenario all --timeout 35 --ping-count 3
```

## Lower-Level Emulation Helpers (Optional)

If you need manual transport impairments (loss, jitter, rate caps) or time-varying RF delay updates outside the static scenario YAML files:

- **Live `tc netem` updates** on Scenario 5 veth links (`ns_sat_cu` / `ns_sat_du`):
  ```bash
  sudo ip netns exec ns_sat_cu tc qdisc change dev veth_isl_cu root netem delay 5ms
  sudo ip netns exec ns_sat_du tc qdisc change dev veth_isl_du root netem delay 5ms
  ```
- **Time-varying ZMQ delay and Doppler relay** (`project/scripts/ntn_delay.py`, `project/scripts/zmq_delay_relay.py`, and `project/scripts/update_delay.sh`) reads `/tmp/ntn_delay_ms` and `/tmp/ntn_doppler_hz` when routing DU2 over relay ports `3100`/`3101`.

See [`docs/orbital_delays.md`](docs/orbital_delays.md) for usage details.

## License

GPLv3 - see [`LICENSE`](LICENSE), `project/ocudu/`, and `project/srsRAN_4G/` for component license information.
