# SSH Honeypot on Azure

A decoy SSH server that records real attacks from the internet. It runs [Cowrie](https://github.com/cowrie/cowrie) on a hardened Ubuntu server in Microsoft Azure.

**Status:** live and collecting data since 25 December 2026. First-day results, detections and an incident report are in my [Threat Detection Lab](https://github.com/sadmankader-dev/threat-detection-lab).

## What it does

Bots constantly scan the internet for SSH servers with weak passwords. This project gives them a fake one. Attackers who "log in" land in an emulated Linux shell, and Cowrie logs the usernames and passwords they try and the commands they run.

## Architecture

```mermaid
flowchart LR
    A[Attackers] -->|port 22| N[Azure firewall]
    M[Admin, one allowed IP] -->|port 50022, SSH key| N
    N -->|redirected to 2222| C[Cowrie honeypot]
    N --> S[Real SSH login]
    C --> L[(JSON logs)]
    C -.->|new outbound connections blocked| X[Internet]
```

| Component | Choice |
|---|---|
| Cloud | Azure VM, 2 vCPUs, 1 GB RAM |
| Operating system | Ubuntu Server 24.04 LTS |
| Honeypot | Cowrie 3.1.13 |
| Firewalls | Azure network security group and iptables |
| Service management | systemd |

## Containing the risk

A honeypot invites attackers in, so the priority was making sure it could not be used to harm anyone else.

- **Approval first:** I checked with university staff before exposing it, because it runs on a student subscription.
- **Separate admin access:** the real SSH login is on a different port, uses a key, and only accepts one IP address.
- **No admin rights:** Cowrie runs as its own unprivileged user.
- **No outbound attacks:** iptables rejects new outbound connections from the Cowrie user.
- **Fails safe:** Cowrie will not start if the firewall service fails to load.
- **Nothing sensitive on the server:** no personal files, passwords or account sign-ins.

The trade-off is that malware attackers try to download is not captured. The commands and links they use are still logged.

### Key firewall rules

```bash
# Stop the honeypot user from opening new outbound connections
iptables -A OUTPUT -m owner --uid-owner cowrie ! -o lo -m conntrack --ctstate NEW -j REJECT

# Send visitors on port 22 to Cowrie
iptables -t nat -A PREROUTING -p tcp --dport 22 -j REDIRECT --to-ports 2222
```

Testing the outbound block:

```text
$ sudo -u cowrie curl -m 5 https://example.com
curl: (7) Failed to connect to example.com port 443 after 5 ms: Couldn't connect to server
```

## Testing before launch

I logged in to the honeypot myself before opening it to the internet, to confirm that it recorded the login and every command:

![Cowrie log of my own test session](cowrie-test-log.png)

## A problem I solved

After I set Cowrie up as a systemd service, it never reached the `active` state. The restart counter was above 20, and `journalctl` showed the cause:

```text
cowrie: error: unrecognized arguments: -n
```

The installed version did not support the `-n` option, so it exited immediately and systemd kept restarting it. I removed the option, set the service type to `forking` with a PID file, and confirmed with a reboot that it came back with zero restarts. The working file is [cowrie.service](cowrie.service).

## Next steps

- [ ] Collect several days of attack data
- [ ] Write a Python script to analyse the logs
- [ ] Publish the most common usernames, passwords and commands
- [ ] Write up what the results mean for securing SSH

## Credits

Built with [Cowrie](https://github.com/cowrie/cowrie), maintained by Michel Oosterhof. I used Claude, an AI assistant, as a guide while building and documenting this project.
