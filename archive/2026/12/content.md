# December 2026

## Finding a way around (2026-12-01)

So this is no hero story or me doing extensive engineering work, instead, this is me coping with my own ISP's incompetence and as the title says, finding a way around it.
My ISP is quite something, but it is also reliable most of the time by Mexican standards. I get a cheap connection, no quotas, no drama, but from time to time (at least once a year) they fuck up.

Well, this time the _oopsie_ came with a nasty mess for my network. Most people in here would not care because a) you don't use your network heavily so you don't notice or b) you use a phone 100% of the time so the switch to your data plan happens transparently. For me, this is not the case, I have cameras, sensors, services, and some IoT behind my routers (mind the plural). This is nothing outstanding though, nowadays most of us have something "smart" around the house. Just as the weekend started, we noticed some blips in our camera feed, and then, gone. Routes to anything hosted in the cloud (and everything is hosted in the cloud) were slow at best. Camera feeds gone. Amazon and Azure. Out. That also somehow messed up with repositories, registries and other parts of my day to day. I thought this was a temporary thing, but after 24 hours I knew something had to be done.

Just 2 days before this mess, I decided to shut down some of my machines too. I had no real use for a dedicated Prometheus instance or a dedicated DNS (Bind9), but I guess I spoke too soon. I repurposed my CUPS server to act as my Pi-hole instance (I had these two separated), and things were working fine until this outage hit. I have no idea what or why this happened. My assumption is some BGP kind of screw up where routes go to an unstable backbone service, but it is hard to pinpoint by just using `dig + mtr + traceroute` so I was in a pickle because my options were to carry on or to connect everything to a VPN.

A VPN sounds fantastic, except that my equipment is not very new, so a VPN client is not available, so my only other option was repurposing a raspberry to act as a router and send the traffic through a tunnel. The caveats here are obvious though: Saturation is no joke when you have to handle traffic from at least 50 nodes.

Asking Gemini (yes, I use it, it works for me), I found about Cloudflare’s `warp` and it was a better option (for me) considering all I needed was a different path than the one my ISP used. Using a different edge has been useful because there’s no much impact latency wise and for privacy concerns… Well, I'm in Mexico.

Setting up warp has been as easy as pointing all my internal traffic to use my pihole instance as gateway (since that’s where warp runs as a tunnel) and I found the capacity was still good to handle DNS and DHCP (all metrics, but traffic ones have not jumped consistently).

So all I had to do in a few lines was starting warp and setting some internal routing:

```
iptables -S FORWARD
iptables -t nat -S POSTROUTING

# Nothing coming out, time to set up some forwarding and NAT
# note I use wlan here, I know, eth would be better, but I am out of ports :-(

iptables -t nat -A POSTROUTING -o CloudflareWARP -j MASQUERADE
iptables -A FORWARD -i wlan0 -o CloudflareWARP -j ACCEPT
iptables -A FORWARD -i CloudflareWARP -o wlan0 -m state --state RELATED,ESTABLISHED -j ACCEPT
```

And just like that, until my ISP fixes their shit, I have a way to get things going for me.
