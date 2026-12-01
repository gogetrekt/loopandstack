---
title: "Put Your ISP Router in Bridge Mode"
date: 2026-12-01 15:00:00 +0700
categories: [Networking]
tags: [bridge-mode, double-nat, router, isp, port-forwarding, xfinity]
description: "Two routers doing the same job is why your port forwards fail and your Xbox reports strict NAT. Bridge mode ends it in five minutes, as long as you check two things first."
author: elena
image:
  path: /assets/img/posts/isp-router-bridge-mode-lead.svg
  alt: "A home router and modem sitting side by side, connected by Ethernet cables (Photo: GizmoRove)"
og_image: /assets/og/put-your-isp-router-in-bridge-mode.png
mermaid: true
faq:
  - q: "What does bridge mode do to my ISP router?"
    a: "It switches off the router half of the box and leaves the modem running. Your ISP gateway stops handing out addresses and stops doing NAT, so your own router gets the public IP address and runs the whole home network."
  - q: "How do I know if I have double NAT?"
    a: "Open your own router's status page and look at its WAN or internet address. If it starts with 192.168, 10, or 172.16 to 172.31, another router in front of it is already translating addresses. A public address there means you are fine."
  - q: "Will bridge mode make my internet faster?"
    a: "No. Double NAT adds no meaningful slowdown on modern hardware, and removing it will not raise your speed. Bridge mode fixes inbound connections: port forwarding, game lobbies, remote access, and UPnP. If none of those are broken, nothing changes."
  - q: "Can I undo bridge mode?"
    a: "Yes. On Xfinity you log back into the Admin Tool at 10.0.0.1 and set Bridge Mode to Disable, but you need a computer wired to the gateway by Ethernet, because its Wi-Fi is off while it is bridged. Keep a cable and the admin password handy."
---

You bought a good router, plugged it in behind the box your ISP sent you, and everything mostly works. Browsing is fine. Streaming is fine. Then your Xbox reports strict NAT, or a port forward you set up does nothing at all, or Plex remote access refuses to connect from outside the house. I have seen this exact complaint in enough home networking threads to call it what it is: two routers doing the same job, and neither one knows the other exists.

That is double NAT, and bridge mode is the fix. It takes about five minutes. But flip the switch without checking two things first and you can knock out your ISP's TV service or strand yourself with no Wi-Fi at all, so the checks come before the steps.

## Two routers, one job

Every home router does NAT, short for network address translation. It takes your one public internet address and shares it among every device in the house, keeping a table of which reply goes where. One router doing that is normal. Two in a row is where it breaks.

Your ISP gateway is a modem and a router in one box. Plug your own router into it and you now have two translation tables in series. Outbound traffic copes fine, which is why browsing and streaming never complain. Inbound traffic has to cross both tables, and that is where things die: a port forward on your router means nothing, because the gateway in front of it never got the memo. UPnP opens ports on your router only. A game console sees the extra layer and reports moderate or strict NAT. Xbox will even spell it out with a "Double NAT detected" message in its network settings.

Here is the shape of it:

```mermaid
flowchart TD
    A[Internet] --> B[ISP gateway<br/>NAT #1]
    B --> C[Your router<br/>NAT #2]
    C --> D[Your devices]
    A --> E[ISP gateway<br/>modem only]
    E --> F[Your router<br/>NAT #1]
    F --> D
```

Left side, two translations. Right side, one. Bridge mode moves you from the left to the right.

## Confirm it in sixty seconds

Do not take my word for it. Open your own router's admin page or app, the one your devices connect to, and find its WAN or internet address. It is on the status page, labeled WAN IP or Internet IP.

If that address starts with 192.168, 10, or 172.16 through 172.31, it is a private address. Another router is sitting in front of yours, translating first. That is double NAT, and it is fixable.

If the address starts with 100.64 through 100.127, that is CGNAT, carrier-grade NAT inside your ISP's own network. Bridge mode will not fix that one, because the second translation layer is not in your house. Call your ISP and ask for a public IP, or live with it. I flag this now because it is the most common reason the fix "doesn't work" for people who did everything right.

If your router's WAN address is a normal public address, you do not have double NAT. Stop here. Your port forward problem is somewhere else.

## Before you touch anything

Bridge mode turns off the gateway's routing and its private Wi-Fi network. Only one device can connect to the gateway while it is bridged: your router. So two checks.

First, do you actually own a router to take over? Bridge mode without a second router leaves you with a modem and no Wi-Fi. If you have not bought one yet, buy it first.

Second, does anything depend on the ISP gateway's router features? Xfinity's Wi-Fi extenders cannot be used in bridge mode, and Xfinity says you cannot enable it while extenders are already activated on the account. Xfinity CyberSecure stops working too. And if your TV or home phone service runs through the gateway, check with your ISP before bridging. Some providers route those services through the gateway's own network, and bridging can break them.

If both checks pass, you are clear to go.

## Xfinity: the exact steps

Xfinity has the cleanest bridge mode switch of the big US cable providers, and its support page documents the whole thing. Sign in to the gateway's Admin Tool at 10.0.0.1 from a device on your home network. The username is admin and the password is on the sticker on the bottom of the gateway, unless you changed it. You may need to allow Admin Tool access in the Xfinity app first, under Wi-Fi, View Wi-Fi equipment, Advanced settings.

Go to Gateway, then At a Glance. Next to Bridge Mode, click Enable and confirm the warning. Xfinity's warning reads plainly: enabling bridge mode will disable the router functionality of the gateway and turn off the private Wi-Fi network. The gateway may restart.

![A hand plugging an Ethernet cable into the yellow WAN port of a white router](/assets/img/posts/isp-router-bridge-mode-cable.svg){: width="350" }

Then run an Ethernet cable from any port on the gateway to your router's WAN or Internet port. Not a LAN port. The yellow one, usually labeled WAN or Internet, is the one that talks to the modem. Restart your router so it requests a fresh address, then check its status page again. The WAN address should now be public, not a 10.0.0.x address.

To undo it, you log back into the same Admin Tool and set Bridge Mode to Disable. Here is the catch people miss: the gateway's Wi-Fi is off while it is bridged, so you need a computer wired to the gateway by Ethernet to get back in. Keep a cable and the admin password somewhere you can find them.

One more Xfinity quirk worth knowing. Through 2026, some XB7 and XB8 gateways shipped firmware where the bridge mode toggle went missing or greyed out. A factory reset, holding the reset button until the front light changes, has restored it for many users. If the toggle is not there, that is the first thing to try.

## Other ISPs do it differently

AT&T does not offer bridge mode at all. It uses IP Passthrough instead, which hands the gateway's public IP address to one device behind it. On a BGW320 or BGW210, open 192.168.1.254, go to Firewall, then IP Passthrough, set Allocation Mode to Passthrough and Passthrough Mode to DHCPS-fixed, pick your router by its MAC address, save, and restart both boxes. AT&T's own documentation [describes IP Passthrough as an alternative to bridged mode](https://www.att.com/Common/storefront/resources/pdf/att_bridged_mode_vs_ip_passthrough_nov2012_v3.pdf?source=ESSZ0SSPR00T1EsEM&wtExtndSource=20210716222312_AT%26T+Community+Forums__COMMUNITY_5178289439), and notes that only one device can sit in passthrough and that it loses the gateway's firewall protection, so your router's firewall is doing that job now.

On Verizon Fios, many installs let you skip the gateway entirely: if the ONT box on your wall has an active Ethernet port, you can plug your router straight into it. And on a generic ISP router, look in the WAN or internet settings for Bridge Mode, Modem Only, or Bridge. The label changes, the idea does not.

If your gateway has no bridge option at all, you still have two workable fallbacks. Put your router in the gateway's DMZ, so all inbound traffic gets forwarded to it. Or flip the problem around: set your own router to access point mode, so it only provides Wi-Fi and the gateway keeps routing. That second option means your port forwards live on the gateway, not your router, but it ends the double NAT just the same.

## After the switch, three quick checks

First, confirm the WAN address on your router is public. If it still starts with 10 or 192.168, the bridge did not take. Reboot both boxes, gateway first, then your router, and check again.

Second, turn off the gateway's Wi-Fi if it is still broadcasting. It should switch off by itself in bridge mode, but a stray network with the old name confuses devices and, worse, confuses you six months from now when you are troubleshooting something else.

Third, while you are already in your router's admin panel, update its firmware. Router flaws get exploited in the wild, and [a cloud flaw in GL.iNet routers was being actively used to plant malware](/posts/own-a-gl-inet-router-a-cloud-flaw-is-being-exploited-check-yours-now/) on devices not long ago. A bridge mode change is a good excuse to do the update you have been putting off.

And a final honest note. Bridge mode will not make your internet faster. Double NAT costs you nothing in speed on modern hardware. What it buys you is a network where inbound connections work the way you expect: game lobbies join, port forwards answer, remote access connects. If none of those were broken for you, bridging changes nothing you can feel. But if they were, five minutes in the Admin Tool is the cheapest fix in home networking.

## Frequently asked questions

**What does bridge mode do to my ISP router?**

It switches off the router half of the box and leaves the modem running. Your ISP gateway stops handing out addresses and stops doing NAT, so your own router gets the public IP address and runs the whole home network.

**How do I know if I have double NAT?**

Open your own router's status page and look at its WAN or internet address. If it starts with 192.168, 10, or 172.16 to 172.31, another router in front of it is already translating addresses. A public address there means you are fine.

**Will bridge mode make my internet faster?**

No. Double NAT adds no meaningful slowdown on modern hardware, and removing it will not raise your speed. Bridge mode fixes inbound connections: port forwarding, game lobbies, remote access, and UPnP. If none of those are broken, nothing changes.

**Can I undo bridge mode?**

Yes. On Xfinity you log back into the Admin Tool at 10.0.0.1 and set Bridge Mode to Disable, but you need a computer wired to the gateway by Ethernet, because its Wi-Fi is off while it is bridged. Keep a cable and the admin password handy.
