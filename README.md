# TCP Hijacking in NAT-Enabled Wi-Fi Networks

This repository contains the research artifacts and proof-of-concept attack code used in our NDSS 2024 and IEEE/ACM Transactions on Networking (ToN) 2025 papers on off-path TCP hijacking in NAT-enabled Wi-Fi networks. It includes implementations and evaluation materials for IPv4/NAT44, NAT64, and NAT66 environments, covering the main attack stages of client port inference, TCP sequence number inference, and session hijacking.

The repository is intended to support reproducibility of the published results and to help researchers study and validate the security implications of vulnerable NAT deployments in a controlled setting.

## Associated Publications

- NDSS 2024: *Exploiting Sequence Number Leakage: TCP Hijacking in NAT-Enabled Wi-Fi Networks* ([paper](./ndss2024-paper.pdf))
- ToN 2025: *Off-Path TCP Hijacking Attack to NAT-Enabled Wi-Fi Networks* ([paper](./ToN2025-paper.pdf))

## Disclaimer and Responsible Use

> [!WARNING]
> The materials in this repository are provided to enable reproducibility of our evaluation and to assist researchers in conducting defensive testing.
>
> Use these materials only for authorized security research, defensive verification, reproduction of our published results, or self-testing on devices and networks that you own or have explicit permission to assess.
>
> Because this repository demonstrates vulnerabilities in NAT-enabled Wi-Fi networks and connected devices, do not use it to attack third-party devices, users, or networks without clear written authorization.
>
> The authors performed all experiments on devices and networks owned by the project team or provided with informed consent for research purposes.
>
> By using the code, scripts, or other materials in this repository, you agree to use them only for defensive research, responsible reproduction, or authorized security evaluation.

## Repository Layout

- `IPv4/`: artifacts and scripts for IPv4/NAT44 experiments
- `NAT64/`: artifacts and scripts for NAT64 experiments
- `NAT66/`: artifacts and scripts for NAT66 experiments

Each of the three directories follows the same high-level workflow:

- `1-infer_port/`: infer the client-side TCP port
- `2-infer_seq/`: infer TCP sequence and acknowledgment information
- `3-hijack_session/`: hijack or disrupt the target TCP session
- `complete_attack/`: scripts and intermediate files for running the full attack pipeline

## Threat Model

The attack model consists of three hosts and one router: a remote server, a victim client, an off-path attacker, and a vulnerable router. The router performs NAT44, NAT64, or NAT66 and acts as the Wi-Fi gateway providing Internet access. The remote server may expose a web application or a TCP service such as SSH or FTP. The victim client (for example, a mobile phone) connects through the router and communicates with the remote server. The off-path attacker is another client connected to the same Wi-Fi network as the victim and exploits sequence-number leakage to infer connection state and hijack an active TCP session.

## Requirements

The attacker machine should install the following dependencies:

- `scapy`
- `libtins`: <http://libtins.github.io/download/>
- Common build and packet-capture utilities, for example:

```bash
sudo apt install git libpcap-dev libssl-dev cmake build-essential scapy netcat-traditional
git clone https://github.com/mfontanini/libtins.git
cd libtins
mkdir build
cd build
cmake ../ -DLIBTINS_ENABLE_CXX11=1
make
sudo make install
sudo ldconfig
```

## Running the Full Attack Script

The example below uses the IPv4/NAT44 setup.

1. On the remote server, start a TCP service that accepts incoming connections.

   For example, to listen on TCP port `1000` with `netcat`:

   ```bash
   sudo nc -lvnvp 1000
   ```

   Make sure any firewall rules allow the traffic.

2. On the victim machine, establish a TCP connection to the remote server.

   ```bash
   sudo apt install netcat-traditional
   nc <remote_server_ip> 1000 -p 32800
   ```

   You may use `tcpdump` or Wireshark to observe the source port, sequence numbers, and acknowledgment numbers of the TCP flow.

3. On the attacker machine, rebuild the required binaries and run the complete attack.

   ```bash
   cd IPv4
   bash ./rebuild_all.sh
   cd complete_attack
   ```

   Update the variables in `attack-ssh.sh` to match your environment, then run:

   ```bash
   sudo bash attack-ssh.sh
   ```

The same directory organization is available under `NAT64/` and `NAT66/` for the corresponding environments.

## Citation

If you use this repository in your research, please cite:

```bibtex
@inproceedings{yang2024ndss,
  title={Exploiting Sequence Number Leakage: TCP Hijacking in NAT-Enabled Wi-Fi Networks},
  author={Yang, Yuxiang and Feng, Xuewei and Li, Qi and Sun, Kun and Wang, Ziqiang and Xu, Ke},
  booktitle={Network and Distributed System Security (NDSS) Symposium},
  year={2024}
}

@article{yang2025ton,
  author={Yang, Yuxiang and Feng, Xuewei and Li, Qi and Sun, Kun and Wang, Ziqiang and Wang, Ao and Xu, Ke},
  title={Off-Path TCP Hijacking Attack to NAT-Enabled Wi-Fi Networks},
  journal={IEEE/ACM Transactions on Networking},
  year={2025},
  volume={33},
  number={6},
  pages={3270-3285},
  doi={10.1109/TON.2025.3586020}
}
```
