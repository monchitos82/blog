# December 2026

## Containerized complexity of our times (2026-12-03)

I have to start by mentioning this entry I am writing is perhaps 10-20 years late, for it to actually be relevant for anything. I wrote a post last year about containers where I took a little dive into what containers are under the hood ([06/25](https://github.com/monchitos82/blog/blob/master/archive/2025/posts/content.md#containers-0625)) and probably is of better use of the reader’s time.

Anyway, as I completed a task of moving things into IaC for containerizing a bunch of services I use, I stumbled upon some realization on how troubling it is to actually manage containers, especially their images.

I rarely rebuild images unless the need calls for it, but I find that using them and managing them contributes to creating a recursive can of worms. Not that I care much about it at this point, after all, _I use as I pull_, but had I cared more, I’d have given up the manager and the simplicity in exchange for good practices and keeping the isolation. I know this last sentence is too convoluted, so let me put it in simple terms:

Most of our pains when it comes to using what someone else has built (and even what we build ourselves) revolve around dependencies. You create software? Good luck making things from scratch. You did not? What are you using? Is it safe? Is it maintained? Is it up to your standards? Can you change it? Can you understand it? If this isn’t too much (**it fucking is!**), you need to jump into the _rabbit hole_ and figure out the same for all the other bits. And all the other bits are already troubling when you remember there is still some work to do within your host machine…s. Maybe that’s why I dislike container orchestrators so much. They don’t make anything simple, they just abstract and put yet another layer of complexity and ignorance into your growing list of tasks. But we’re talking design here, and I won’t steer from the main idea, which is:

The burden of taking care of all the pieces, well, grows as you add more pieces, and that is exactly what we do when we add the _engine_ and the images. Is it rootless? Is it tainted? Is it patched? Is it the official version?

Our incompetence around tooling has deprived us from using what the kernel maintainers already provided, but that’s something else, although, knowing how to use a fucking cgroup is no small deal.

As I said, this entry is irrelevant now that we have a ton of abstractions and machines running in God knows what, over God knows who, let alone the API and the managed mesh layers and the myriad of services around that will eventually just run a short lived instance of our piece of shit NodeJS unstable application.

For what it's worth, I had fun building the plans. I had fun connecting the dots; even if it is overkill and useless to have everything OTEL and something Kafka or something Postgres, I had a ball, but I would never, in a million years, wish on doing all this again over some AWS/Azure hosted kubernetes cluster and spend days weeping over my shitty network issues, praying for Claude to be less incompetent than me and actually spit out a config that works. For now, I just get to push my changes and play prompting for solving the [Advent of Code](https://adventofcode.com/2026) problems realizing my dream of ever doing software engineering again (nah) is cooked.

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
