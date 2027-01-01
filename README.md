# Network Automation Lab

A server's network set up **by hand with Netplan**, then changed **with one Ansible command** from a second machine, without logging in to the server. Coursework for CST 436-2 System Administration and Maintenance, Uva Wellassa University of Sri Lanka.

[![Demo video: manual vs automated network setup](media/thumbnail.png)](https://lnkd.in/p/gkB9Xt8K)

**[Demo video](https://lnkd.in/p/gkB9Xt8K)** (2 minutes, captioned) · [download](media/demo.mp4?raw=1)

| | Manual | Automated |
|---|---|---|
| Where you work | On the server | On a control node |
| Tool | Netplan | Ansible playbook that pushes a Netplan file |
| Change | `.103` (DHCP) to `.50` (static) | adds `.60` and new DNS servers |
| 100 servers | 100 logins and edits | The same one command |

## Setup

Two Ubuntu Server VMs in VirtualBox, each with a NAT adapter (internet) and a host-only one (`192.168.56.0/24`). `target` is a full clone of `control` with new MAC addresses, hostname and machine ID.

```mermaid
flowchart LR
    C["control<br/>Ansible<br/>192.168.56.102"] -- "SSH keys" --> T["target<br/>.103, then .50, then .50 + .60"]
```

| Path | Purpose |
|---|---|
| `netplan/99-static.yaml` | Static `.50`, written by hand |
| `netplan/50-dhcp.yaml` | Clean DHCP config for the clone |
| `netplan/60-internet.yaml` | Internet on the NAT adapter |
| `ansible/inventory.ini`, `playbook.yml` | Which machine, and what to do (applies only if the file changed) |
| `ansible/99-static.yaml` | The settings the playbook pushes |

## Run it yourself

**Part 1: manual (on the target)**

```bash
ip -4 a show enp0s8                                  # before: 192.168.56.103
sudo nano /etc/netplan/99-static.yaml                # paste netplan/99-static.yaml
sudo chmod 600 /etc/netplan/99-static.yaml
sudo netplan apply
ip -4 a show enp0s8                                  # after: 192.168.56.50
```

**Part 2: automated (on the control node)**

```bash
sudo apt install -y ansible
ssh-keygen                                           # accept the defaults
ssh-copy-id student@192.168.56.50                    # password-less SSH to the target

cd ansible
ansible all -i inventory.ini -m ping                 # expect "pong"
ansible-playbook -i inventory.ini playbook.yml -K    # -K asks for the target's sudo password
ansible all -i inventory.ini -a "ip -4 addr show enp0s8"   # expect .50 and .60
```

The playbook keeps `.50` and only *adds* `.60`, so the SSH session Ansible is using never drops.

**Reset the target for another run**

```bash
sudo rm /etc/netplan/99-static.yaml && sudo reboot   # back to DHCP (.103)
```

## Troubleshooting (problems I actually hit)

| Symptom | Fix |
|---|---|
| Ubuntu install stuck at "installing kernel", turtle icon in VirtualBox (Hyper-V underneath) | Turn off Hyper-V, Virtual Machine Platform, Windows Hypervisor Platform and Memory Integrity; `bcdedit /set hypervisorlaunchtype off`; restart; install with the NAT cable unplugged |
| `ping google.com` fails after an offline install | Add `netplan/60-internet.yaml`, then `sudo netplan apply` |
| `rm /etc/machine-id` fails on the clone | `sudo truncate -s 0 /etc/machine-id && sudo systemd-machine-id-setup` |
| `netplan apply`: cannot find unique matching interface (old MAC addresses) | Move the installer's file out of `/etc/netplan` and use `netplan/50-dhcp.yaml` |
| `Could not match supplied host pattern` | First line of `inventory.ini` must be exactly `[servers]` |
| `Timeout waiting for privilege escalation prompt` (`sudo-rs`) | `sudo update-alternatives --set sudo /usr/bin/sudo.ws` |
| `Could not find or access '99-static.yaml'` | The file was saved as `.yml`; rename it |

## What I learned

- The same playbook gives the same result on one machine or a thousand, with no typos.
- Netplan files are read in order: `99-` overrides `50-`.
- Add the new IP before removing the old one, so your own connection survives.
- A clone copies MAC-based settings, hostname and machine ID; change them all.

## License

Copyright (c) 2026 Induwara Ihalavithana. All rights reserved.

## Author

**Induwara Ihalavithana** · [Portfolio](https://induwara-ihalavithana.vercel.app) · [GitHub](https://github.com/InduwaraIhalavithana)
