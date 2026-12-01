---
layout: post
title: "Who Holds the Steering Wheel? Opacity and Consolidation in CDN Replica Selection"
date: 2026-12-01
paper_authors: "R. Kumar, F. E. Bustamante, M. Flores"
paper_venue: "NINeS 2026"
paper_url: "https://drops.dagstuhl.de/entities/document/10.4230/OASIcs.NINeS.2026.23"
week: 10
tags: [CDN replica selection, anycast, regional anycast, DNS, consolidation, centralization]
---

## Key Idea
When a user opens a website, the CDN decides which of its servers (replicas) delivers the content, but CDN operators rarely share how they decide. With DNS-based steering, the CDN picks a replica close to the user's DNS resolver. With anycast, many sites share one IP address and BGP routing picks the site, while regional anycast uses DNS to pick a region and BGP to pick the site inside it. The choice affects more than performance, since DNS-based steering depends on resolvers, and a few large companies run more and more of them. The authors infer the method from the outside: a RIPE Atlas probe resolves the same content through resolvers at five distances, from the same metro area to a distant region, and pings the replicas it is given. If latency grows as the resolver gets farther away, the CDN uses DNS, if it stays the same, anycast, and if it changes only across regions, regional anycast. The method gives the right answer for Akamai, Cloudflare, and Edgio, whose strategies are known, so the authors apply it to 17 CDNs behind the top websites in 19 countries. Most of these CDNs use DNS, which also delivers the largest share of bytes, although anycast serves more resources by count, and Google and Fastly mix both.

## Critique
The approach is simply but smart: it needs no cooperation from the CDNs and is checked against three whose strategies are known, and the authors discuss its limits openly. It is less clear what to do with the results. Framing replica selection as a sociotechnical risk is listed as the first contribution, but resilience, sovereignty, and control are only raised as open questions. I would also like to see more on why operators choose a method, for example why Google mixes DNS and anycast while most other CDNs get a single label, even those that also serve varied content. Finally, Google's results looked unclear until its resources were split into two groups, each clearly matching one method: its own services use DNS, while content it hosts for others more often uses anycast. I wonder if other CDNs hide similar splits, for example by region, where a CDN that looks DNS-based overall uses anycast in some countries. The paper only gives each CDN an overall label and shows detailed results for a few countries, so this is hard to tell.

## Connections
Like [Mücke et al.](https://dl.acm.org/doi/10.1145/3768988) in [my Week 4 post on QUIC deployments](/cs440-blog/2026/10/20/waiting-for-quic/), this paper infers how large providers work without access to their systems. Both still get some answers from operators: Meta explained its connection IDs, and Edgio confirmed which locations share a region. [Baltra et al.](https://drops.dagstuhl.de/entities/document/10.4230/OASIcs.NINeS.2026.4) in [my Week 2 post on partial reachability](/cs440-blog/2026/10/01/partial-reachability/) also use RIPE Atlas, but with thousands of probes and few targets, while this paper uses one probe per country which accessed many web resources. Finally, just as CDN operators do not share how they steer users, Starlink does not document its reconfigurations, so [LeoCC](https://dl.acm.org/doi/10.1145/3718958.3750491) from [my Week 7 post](/cs440-blog/2026/11/10/leo-satellite-dynamics/) infers them from ping gaps, and this paper infers steering from ping latency.
