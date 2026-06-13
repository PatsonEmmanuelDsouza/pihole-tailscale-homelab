# Network-Wide Ad Blocking with a Raspberry Pi (Pi-hole + Tailscale)

This project turns a Raspberry Pi into a **network-wide ad blocker** that you can use **from anywhere in the world**.

In plain terms:

- **Pi-hole** blocks ads and trackers for *every* device on your home network at once — no app or browser extension needed on each device.
- **Tailscale** creates a secure, private tunnel so your phone and laptop can use that same ad blocking even when you're away from home (on mobile data, a café Wi-Fi, etc.).
- **ufw** (a simple firewall) locks down the Pi so only the traffic you trust can reach it.

The end result: **ad blocking everywhere, on every device, securely.**

---

## Table of Contents

**Part 1 — The Concepts (how it works)**

1. [How DNS works](#1-how-dns-works)
2. [What is Pi-hole?](#2-what-is-pi-hole)
3. [IP addresses and CIDR notation](#3-ip-addresses-and-cidr-notation)

**Part 2 — Building It (step by step)**

4. [Step 1: Give the Pi a static IP](#step-1-give-the-pi-a-static-ip)
5. [Step 2: Set up the firewall (ufw)](#step-2-set-up-the-firewall-ufw)
6. [Step 3: Install Pi-hole](#step-3-install-pi-hole)
7. [Step 4: Set up Tailscale (use it anywhere)](#step-4-set-up-tailscale-use-it-anywhere)
8. [Step 5: Use the Pi as a VPN (appear to be at home)](#step-5-use-the-pi-as-a-vpn-appear-to-be-at-home)

---

## How it all fits together

Here's the journey of a single request when a device asks "what's the IP address for `example.com`?":

```
Your phone/laptop  ──►  Raspberry Pi (Pi-hole)  ──►  is the domain an ad/tracker?
                                                       │
                                  ┌────────────────────┴───────────────────┐
                                  │                                        │
                            YES (blocked)                             NO (allowed)
                                  │                                        │
                       returns a "dead" address                 forwards to a real DNS
                       (0.0.0.0 / NXDOMAIN)                      server (Cloudflare/Google)
                                  │                                        │
                          ad never loads                          you get the real IP
```

When you're **away from home**, Tailscale wraps that whole conversation in an encrypted tunnel back to your Pi, so you get the same protection on any network.

---

# Part 1 — The Concepts

## 1. How DNS works

**DNS (Domain Name System)** is the phonebook of the internet. Humans remember names like `google.com`, but computers talk to each other using numeric **IP addresses** like `142.250.0.0`. DNS is the service that translates the name into the number.

Every time you visit a website, your device first asks a DNS server: *"What's the IP address for this domain?"* Only after it gets the number can it actually connect.

### What is a DNS sinkhole?

A **DNS sinkhole** is a DNS server that deliberately gives back a "dead" answer for certain domains. Instead of returning the real IP for `ads.tracker.com`, it returns something non-routable (like `0.0.0.0`) or simply says "this domain doesn't exist" (`NXDOMAIN`).

The result: the ad or tracker can never load, because your device never learns where to find it.

> **Fun fact:** Your computer checks a local `hosts` file *before* asking a DNS server. You can block a domain on a single machine by adding it there — Pi-hole just does this for your *entire network* at once, automatically, for millions of known ad domains.

---

## 2. What is Pi-hole?

**Pi-hole** is a network-wide DNS sinkhole. Rather than installing an ad blocker on every single device (phone, laptop, smart TV, etc.), you point your whole network's DNS at the Raspberry Pi, and it filters ads for everything at once.

How it works:

1. You configure your devices (or your router) to use the Pi as their DNS server.
2. Pi-hole keeps a huge **blocklist** of known ad and tracker domains.
3. When a device asks for a domain:
   - **If it's on the blocklist** → Pi-hole returns a dead address (`0.0.0.0` / `NXDOMAIN`) and the ad is blocked.
   - **If it's a normal domain** → Pi-hole forwards the request to a real "upstream" DNS server (like Cloudflare or Google), gets the real IP, and passes it back.

The big advantage: **no software needed on each device.** Block once, protect everything.

---

## 3. IP addresses and CIDR notation

### What is an IP address?

An **IPv4 address** is the number assigned to every device on a network so it can be found and communicated with.

- It's a **32-bit number**, split into **4 groups of 8 bits** (called *octets*), written in "dotted-decimal" form.
- Example: `192.168.1.15`
- Because it's 32 bits, the total number of possible addresses is 2³² ≈ **4.3 billion**.

### A quick bit of history: classful addressing

In the early internet, addresses were handed out in fixed-size "classes":

| Class | First octet | Typical use | Approx. hosts |
| ----- | ----------- | ----------- | ------------- |
| A | 1–126 | Huge global networks | ~16.7 million (2²⁴ − 2) |
| B | 128–191 | Universities, large companies | ~65,534 (2¹⁶ − 2) |
| C | 192–223 | Small networks | 254 (2⁸ − 2) |
| D | 224–239 | Multicast | — |
| E | 240–255 | Experimental | — |

> In each block, two addresses are always reserved: the **first** is the *network address* (names the network itself), and the **last** is the *broadcast address* (used to send a message to every device on the network at once).

The problem: classes were wasteful. If a company needed 500 addresses, a Class C (254) was too small, so they'd get a Class B (65,534) — wasting ~65,000 addresses.

### CIDR notation (the modern fix)

**CIDR (Classless Inter-Domain Routing)** replaced the rigid classes. It lets you slice IP ranges into **custom sizes** instead of fixed blocks.

You'll see it written as an address followed by a slash and a number, e.g. `192.168.1.0/24`.

- The number after the `/` says **how many bits are the "network" part**.
- `/24` means the first 24 bits identify the network, leaving the last 8 bits (2⁸ = 256 addresses) for devices.
- So `192.168.1.0/24` covers `192.168.1.0` through `192.168.1.255` — a typical home network.

You'll use this notation in the firewall and static-IP steps below.

---

# Part 2 — Building It

> **Assumptions:** You have a Raspberry Pi running Raspberry Pi OS, connected to your network by **Ethernet**, and you can reach it over SSH. The examples assume a home network of `192.168.1.0/24` — adjust the numbers to match yours.

## Step 1: Give the Pi a static IP

**Why this matters:** Every device will be pointed at the Pi for DNS. If the Pi's IP address changes (which can happen when it reboots), every device suddenly can't resolve domains — and may lose internet access. So the Pi **must** keep the same IP forever. This is called a **static IP**.

### NetworkManager and `nmcli`

Modern Raspberry Pi OS manages connections with a background service called **NetworkManager** (it handles the "just make networking work" tasks like connecting Ethernet or Wi-Fi). We configure it with a command-line tool called **`nmcli`**.

Set the static IP:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.method manual \
  ipv4.addresses 192.168.1.205/24 \
  ipv4.gateway 192.168.1.1 \
  ipv4.dns "1.1.1.1,8.8.8.8"
```

What each part does:

- `"Wired connection 1"` — the Ethernet connection (`eth0`) we're editing.
- `ipv4.method manual` — stop using automatic (DHCP) addressing; we'll set it by hand.
- `ipv4.addresses 192.168.1.205/24` — always use `192.168.1.205` on this `/24` network.
- `ipv4.gateway 192.168.1.1` — the router, the Pi's way out to the internet.
- `ipv4.dns "1.1.1.1,8.8.8.8"` — DNS servers for the Pi *itself* (Cloudflare and Google).

Then disable Wi-Fi (so the Pi can't grab a second, different address) and bring the wired connection up:

```bash
sudo rfkill block wifi; sudo nmcli connection up "Wired connection 1"
```

This stops Wi-Fi, then activates the connection on `eth0` with the new settings.

---

## Step 2: Set up the firewall (ufw)

### What is a firewall?

A **firewall** monitors all incoming and outgoing network traffic and decides what to allow or block based on a set of **rules**. It's the barrier between traffic you trust and traffic you don't.

- If a piece of traffic doesn't match any specific rule, it falls back to a **default policy**.
- The safe, standard default is: **deny all incoming**, **allow all outgoing**.

### netfilter, iptables, and ufw

- **netfilter** is the actual firewall built into the Linux kernel.
- **iptables / nftables** are command-line tools that let you read and write netfilter's rules — but their syntax is complex.
- **ufw (Uncomplicated Firewall)** is a friendly, high-level layer on top. You type simple commands, and ufw translates them into the complex iptables rules for you.

### The setup

```bash
# 1. Install ufw
sudo apt update && sudo apt install ufw -y

# 2. Set the safe defaults
sudo ufw default deny incoming
sudo ufw default allow outgoing

# 3. Allow SSH so you don't lock yourself out
sudo ufw allow ssh

# 4. Allow devices on your network to reach the Pi's DNS (port 53)
sudo ufw allow from 192.168.1.0/24 to any port 53 proto tcp
sudo ufw allow from 192.168.1.0/24 to any port 53 proto udp

# 5. Allow your network to reach the Pi-hole admin page (port 8080, set in Step 3)
sudo ufw allow from 192.168.1.0/24 to any port 8080 proto tcp

# 6. Turn the firewall on
sudo ufw enable

# 7. Check the rules
sudo ufw status verbose
```

A few notes on the important rules:

- **Port 53** is the standard DNS port — this is what lets other devices use Pi-hole. We restrict it to your local network (`192.168.1.0/24`) so the Pi isn't an open DNS server to the whole internet.
- **Port 8080** is for the Pi-hole web dashboard (we move it off the default port 80 in the next step). Restricting it to your LAN keeps the admin page private.

Your `ufw status verbose` should look roughly like this:

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    Anywhere
53/tcp                     ALLOW IN    192.168.1.0/24
53/udp                     ALLOW IN    192.168.1.0/24
8080/tcp                   ALLOW IN    192.168.1.0/24
22/tcp (v6)                ALLOW IN    Anywhere (v6)
```

---

## Step 3: Install Pi-hole

Run the official installer:

```bash
curl -sSL https://install.pi-hole.net | bash
```

During setup, when asked for the **upstream DNS provider**, choose one (these are the real DNS servers Pi-hole forwards *allowed* requests to):

- `1.1.1.1` (Cloudflare), or
- `8.8.8.8` (Google)

### Move the admin dashboard to port 8080

By default the Pi-hole web dashboard runs on **port 80**, the well-known port for regular web (HTTP) traffic. To avoid clashing with anything else and keep things tidy, move it to **8080**:

```bash
sudo pihole-FTL --config webserver.port "8080"
```

You can now open the dashboard at `http://192.168.1.205:8080/admin` (this is the port we allowed through the firewall in Step 2).

### Point your devices at Pi-hole

To actually start blocking ads, tell your devices to use the Pi for DNS:

- **Easiest (whole network):** set your **router's** DNS server to `192.168.1.205`. Every device that joins your network is now protected automatically.
- **Per device:** manually set the DNS server to `192.168.1.205` in each device's network settings.

---

## Step 4: Set up Tailscale (use it anywhere)

So far, Pi-hole only protects you **at home**. Tailscale fixes that.

**Tailscale** builds a secure, encrypted private network (a "tailnet") between your devices — no matter where they physically are. It creates an encrypted tunnel from your phone or laptop straight back to your Pi, so you can use Pi-hole's ad blocking on mobile data, public Wi-Fi, anywhere.

### Install Tailscale on the Pi

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

Follow the login link to connect the Pi to your tailnet.

### Install Tailscale on your other devices

Install the Tailscale app on your phone and laptop and log in with the **same account**. They'll all join the same private network and can now reach the Pi directly.

### Use the Pi as your DNS over Tailscale

In the [Tailscale admin console](https://login.tailscale.com/admin/dns):

1. Add the Pi's Tailscale IP as a **global nameserver**.
2. Turn on **Override local DNS** so your devices use Pi-hole everywhere.

Finally, allow DNS traffic that arrives over the Tailscale tunnel through the firewall:

```bash
sudo ufw allow in on tailscale0
```

`tailscale0` is the virtual network interface Tailscale creates. This rule trusts traffic coming through the encrypted tunnel.

**The payoff:** your phone now has an encrypted tunnel to your Pi, so you get ad blocking **anywhere in the world** — not just at home.

---

## Step 5: Use the Pi as a VPN (appear to be at home)

Tailscale can do more than DNS. With an **exit node**, you can route *all* of your device's internet traffic through the Pi at home. To the outside world, it looks like you're browsing from your house — useful for reaching home-only services or appearing to be on your home connection while travelling.

### On the Pi: enable IP forwarding

For the Pi to pass traffic on behalf of other devices, the Linux kernel needs **IP forwarding** turned on:

```bash
echo 'net.ipv4.ip_forward = 1' | sudo tee -a /etc/sysctl.d/99-tailscale.conf
echo 'net.ipv6.conf.all.forwarding = 1' | sudo tee -a /etc/sysctl.d/99-tailscale.conf
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf
```

### On the Pi: advertise as an exit node

```bash
sudo tailscale up --advertise-exit-node
```

> Want to reach *every* device on your home network remotely (not just the Pi)? Also advertise your home subnet:
> ```bash
> sudo tailscale up --advertise-exit-node --advertise-routes=192.168.1.0/24
> ```

### Approve it in the admin console

Go to the [Machines page](https://login.tailscale.com/admin/machines), open your Pi, and **enable** the exit node (and any advertised routes) in its route settings. New routes must be approved before they work.

### On your phone/laptop: turn it on

In the Tailscale app, pick your Pi under **Exit Node**. All your traffic now flows through home — encrypted the whole way, with Pi-hole blocking ads on top.

**The result:** ad blocking *and* a personal VPN that makes it seem like you're still sitting at home, on every device, from anywhere.
