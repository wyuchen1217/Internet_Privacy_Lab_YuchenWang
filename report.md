# Internet Privacy Lab — Yuchen Wang

## 1. Setup

I chose `nytimes.com` as the target website. Before the unencrypted-DNS capture, I cleared the browser cache and flushed the Windows DNS resolver cache with `ipconfig /flushdns` so that the page load would generate fresh DNS lookups. I started Wireshark on my active Wi-Fi interface before loading the site, loaded the site once, stopped the capture after the page finished loading, and then used the `dns` display filter to inspect the DNS traffic.

In the plaintext-DNS capture, my host was `192.168.4.60` and the immediate DNS destination was `192.168.4.1`. A representative packet showed a DNS query for `nytimes.com` sent over UDP destination port 53. The `192.168.4.1` address is the local resolver/forwarder observed in my trace; the capture alone does not establish which upstream resolver operator it used.

For submission, I exported only the displayed DNS packets using **File → Export Specified Packets → Displayed** and saved them as `dns.pcap`.

## 2. Unencrypted DNS Capture

I extracted and de-duplicated the `dns.qry.name` values. The capture window contained 45 distinct queried hostnames:

```text
5290727.fls.doubleclick.net
a.et.nytimes.com
a.nytimes.com
a1.nyt.com
accounts.google.com
acrobat.adobe.com
ad.doubleclick.net
adservice.google.com
als-svc.nytimes.com
ats-wrapper.privacymanager.io
beacons.gcp.gvt2.com
cdn.brandmetrics.com
collector.brandmetrics.com
dd.nytimes.com
eg.nytimes.com
encrypted-tbn0.gstatic.com
g1.nyt.com
geo.privacymanager.io
google.com
iteratehq.com
launchpad-wrapper.privacymanager.io
launchpad.privacymanager.io
lh3.googleusercontent.com
nytimes.com
optimizationguide-pa.googleapis.com
pay.google.com
platform.iteratehq.com
play.google.com
pnytimes.chartbeat.net
purr.nytimes.com
rumcdn.geoedge.be
safebrowsing.googleapis.com
samizdat-graphql.nytimes.com
sb.scorecardresearch.com
securepubads.g.doubleclick.net
static.chartbeat.com
static.nytimes.com
static01.nyt.com
static01.nytimes.com
vp.nyt.com
www.datadoghq-browser-agent.com
www.google.com
www.googletagmanager.com
www.gstatic.com
www.nytimes.com
```

A methodological caveat is important: Wireshark captured the whole Wi-Fi interface, not only requests caused by the NYTimes page. Several entries, especially `acrobat.adobe.com`, `optimizationguide-pa.googleapis.com`, `safebrowsing.googleapis.com`, `beacons.gcp.gvt2.com`, and possibly `encrypted-tbn0.gstatic.com`, appear to be browser/application background traffic rather than direct NYTimes dependencies. I kept them in the raw list because they were genuinely present in the capture window, but I mark them below rather than pretending that NYTimes necessarily initiated them.

## 3. Domain → Company → First/Third-Party Table

| Domain | Owning company | First- or third-party |
|---|---|---|
| `5290727.fls.doubleclick.net` | Google/Alphabet | third |
| `a.et.nytimes.com` | The New York Times Company | first |
| `a.nytimes.com` | The New York Times Company | first |
| `a1.nyt.com` | The New York Times Company | first |
| `accounts.google.com` | Google/Alphabet | third |
| `acrobat.adobe.com` | Adobe | third — likely background |
| `ad.doubleclick.net` | Google/Alphabet | third |
| `adservice.google.com` | Google/Alphabet | third |
| `als-svc.nytimes.com` | The New York Times Company | first |
| `ats-wrapper.privacymanager.io` | LiveRamp | third |
| `beacons.gcp.gvt2.com` | Google/Alphabet | third — likely background |
| `cdn.brandmetrics.com` | Brand Metrics | third |
| `collector.brandmetrics.com` | Brand Metrics | third |
| `dd.nytimes.com` | The New York Times Company | first |
| `eg.nytimes.com` | The New York Times Company | first |
| `encrypted-tbn0.gstatic.com` | Google/Alphabet | third — possibly background |
| `g1.nyt.com` | The New York Times Company | first |
| `geo.privacymanager.io` | LiveRamp | third |
| `google.com` | Google/Alphabet | third |
| `iteratehq.com` | Iterate | third |
| `launchpad-wrapper.privacymanager.io` | LiveRamp | third |
| `launchpad.privacymanager.io` | LiveRamp | third |
| `lh3.googleusercontent.com` | Google/Alphabet | third |
| `nytimes.com` | The New York Times Company | first |
| `optimizationguide-pa.googleapis.com` | Google/Alphabet | third — likely Chrome background |
| `pay.google.com` | Google/Alphabet | third |
| `platform.iteratehq.com` | Iterate | third |
| `play.google.com` | Google/Alphabet | third |
| `pnytimes.chartbeat.net` | Chartbeat | third |
| `purr.nytimes.com` | The New York Times Company | first |
| `rumcdn.geoedge.be` | GeoEdge | third |
| `safebrowsing.googleapis.com` | Google/Alphabet | third — likely browser background |
| `samizdat-graphql.nytimes.com` | The New York Times Company | first |
| `sb.scorecardresearch.com` | Comscore / ScorecardResearch | third |
| `securepubads.g.doubleclick.net` | Google/Alphabet | third |
| `static.chartbeat.com` | Chartbeat | third |
| `static.nytimes.com` | The New York Times Company | first |
| `static01.nyt.com` | The New York Times Company | first |
| `static01.nytimes.com` | The New York Times Company | first |
| `vp.nyt.com` | The New York Times Company | first |
| `www.datadoghq-browser-agent.com` | Datadog | third |
| `www.google.com` | Google/Alphabet | third |
| `www.googletagmanager.com` | Google/Alphabet | third |
| `www.gstatic.com` | Google/Alphabet | third |
| `www.nytimes.com` | The New York Times Company | first |

**Counts.** I observed **45 distinct queried hostnames**. Fifteen were NYTimes/NYT first-party hostnames and 30 were third-party or background hostnames. Under the lab's company roll-up convention, the captured set represents **10 distinct owning companies**: The New York Times Company, Google/Alphabet, Adobe, LiveRamp, Brand Metrics, Iterate, Chartbeat, GeoEdge, Comscore, and Datadog.

The company count should not be interpreted as proof that all 10 companies were invoked by NYTimes itself, because several captured names are likely unrelated background traffic. The table separates this capture artifact from the first/third-party ownership classification.

## 4. Who Can See Your Activity & Concerns

### On-path network observers / ISP

In the unencrypted capture, `nytimes.com` was literally visible inside a UDP/53 DNS packet from `192.168.4.60` to `192.168.4.1`. Therefore an observer that can actually see this traffic on path — for example, the access-point/router operator, the ISP on the relevant path, or a privileged observer on an open or otherwise monitorable Wi-Fi network — can learn the queried hostname. Merely being another client on a properly protected Wi-Fi network does not automatically guarantee visibility into every other client's unicast traffic, but an observer with access to the network path can read plaintext DNS.

The privacy concern is that repeated DNS queries can be assembled into a browsing-interest history. An ISP or network operator has a broad vantage point across many destinations, so the concern is not limited to one advertising request; it is the possibility of longitudinal browsing metadata, retention, profiling, disclosure, or monetization.

### DNS resolver / forwarder

The immediate DNS endpoint in my plaintext trace was `192.168.4.1`. A DNS resolver or forwarder must learn the queried name in order to answer or forward the lookup, so it has direct query visibility. My packet capture establishes the local resolver/forwarder address but does not prove the identity of its upstream recursive resolver.

The privacy concern is concentration: a resolver can potentially observe a very large fraction of a user's domain lookups over time. This is different from a single website tracker because the resolver's visibility spans many websites.

### The New York Times

NYTimes first-party domains such as `nytimes.com`, `www.nytimes.com`, `static.nytimes.com`, and other `nytimes.com`/`nyt.com` names are expected parts of loading the site. The publisher can naturally observe requests sent to its own infrastructure and can associate them with IP addresses, timestamps, cookies, sessions, or account state depending on the request.

My concern here is primarily first-party logging and account/session analytics rather than cross-site tracking by an unrelated company.

### Google / DoubleClick

The capture contained several Google advertising and service names, including `5290727.fls.doubleclick.net`, `ad.doubleclick.net`, `securepubads.g.doubleclick.net`, `adservice.google.com`, and `www.googletagmanager.com`. Relative to NYTimes these are third-party domains. The privacy concern is stronger for advertising and measurement infrastructure because it can contribute to ad delivery, measurement, and potentially cross-site profiling. Some other Google names in the capture appear to be browser background services, so I do not attribute every Google query to NYTimes.

### Chartbeat

`pnytimes.chartbeat.net` and `static.chartbeat.com` are third-party Chartbeat domains. Chartbeat is an analytics platform for digital publishers, so its visibility is related to audience and engagement measurement. The concern differs from an ad network: the primary role is publisher analytics, but it still means another company participates in observing aspects of a page visit.

### Comscore / ScorecardResearch

`sb.scorecardresearch.com` belongs to the Comscore/ScorecardResearch market-research ecosystem. Its stated purpose includes studying Internet usage and behavior. The privacy concern is audience measurement and aggregation of browsing-related behavioral data rather than direct delivery of NYTimes content.

### Brand Metrics, LiveRamp, Iterate, GeoEdge, and Datadog

The remaining third parties have different roles. Brand Metrics provides advertising/brand-lift measurement; LiveRamp's Privacy Manager/LaunchPad infrastructure is connected to consent and advertising technology; Iterate provides customer-feedback tooling; GeoEdge monitors advertising for security and quality; and Datadog RUM provides client-side performance/user-experience monitoring. These are all third parties relative to NYTimes, but the privacy implications are not identical: an advertising identity/measurement company raises different profiling concerns from an ad-security service or a performance-monitoring service.

## 5. Encrypted DNS Repeat

Chrome would not let me enable Secure DNS and displayed the message that the setting was disabled on a managed browser. I checked `chrome://policy`, but it showed **No policies set**. Rather than editing system policy or the registry, I used Firefox for the encrypted-DNS repeat. Firefox showed the status **“DNS over HTTPS is using the provider Cloudflare.”**

I cleared caches again, flushed the Windows DNS cache, started a new Wireshark capture, and loaded the same site, `https://www.nytimes.com`.

With the Wireshark `dns` filter applied to the DoH capture, only eight unrelated background DNS packets were visible, involving `c.pki.goog` and `westus2-2.in.applicationinsights.azure.com`. Importantly, there were **no NYTimes-related plaintext DNS queries** such as `nytimes.com`, `www.nytimes.com`, or the third-party page-load names seen in the first capture.

I then filtered for Cloudflare HTTPS traffic. The trace showed encrypted traffic between my host and `162.159.61.4` on TCP destination port 443, with TLS application data. `162.159.61.4` falls inside Cloudflare's published `162.158.0.0/15` address range. Together with Firefox explicitly reporting Cloudflare as its DoH provider, this is evidence that the DNS lookups moved from plaintext port 53 traffic to an encrypted HTTPS connection to the resolver.

**Who can see my activity now?** The local network/ISP no longer sees the DNS query names in plaintext between my browser and the DoH resolver. Cloudflare, however, is now the resolver and therefore must learn the DNS names it resolves. NYTimes and third-party services that I actually connect to still see connections and requests to their own infrastructure. The ISP/on-path observer also continues to see network metadata such as destination IP addresses and, in my capture, plaintext TLS SNI values.

## 6. Privacy Tradeoffs: ISP vs Resolver Trust, SNI, ECH

### Trust shift

DoH changed *who* I must trust rather than eliminating trust. Before DoH, the plaintext query to the local DNS path exposed `nytimes.com` to on-path observers and the resolver. After enabling Firefox DoH, those DNS names were encrypted on the path to Cloudflare, so the ISP/local observer lost direct DNS-query visibility. Cloudflare gained concentrated resolver visibility because it now performs the lookups.

This can be a privacy improvement when the local network or ISP is less trusted, because passive on-path DNS inspection becomes harder. The tradeoff is centralization: one resolver can see a large portion of a user's DNS activity. Whether that is a net privacy win therefore depends on the user's threat model and trust in the chosen resolver's policies and practices.

### SNI still leaked in my capture

DoH did **not** hide the hostname everywhere. In the DoH capture, Wireshark displayed multiple TLS 1.3 ClientHello packets with plaintext SNI, including:

```text
Client Hello (SNI=nytimes.com)
Client Hello (SNI=www.nytimes.com)
Client Hello (SNI=static01.nytimes.com)
Client Hello (SNI=a.et.nytimes.com)
Client Hello (SNI=als-svc.nytimes.com)
```

For the selected `www.nytimes.com` packet, Wireshark explicitly showed the `server_name` extension with `name=www.nytimes.com`. Therefore an on-path observer could still infer that I was connecting to NYTimes even though the DNS lookup itself was encrypted.

### Destination IP still leaked

The same selected TLS packet showed:

```text
Source Address:      192.168.4.60
Destination Address: 151.101.129.164
SNI:                 www.nytimes.com
```

The destination IP must remain available to the network for routing, so DoH does not encrypt it. In my own trace, the visible SNI directly linked `151.101.129.164` to `www.nytimes.com`; even without SNI, destination IPs can still provide site/CDN clues, although shared hosting can make an IP less precise than a hostname.

### ECH

Encrypted Client Hello (ECH) encrypts sensitive fields in the TLS ClientHello, including the real SNI. If ECH had protected this NYTimes connection, the explicit `SNI=www.nytimes.com` leak demonstrated above would be addressed. ECH does **not**, by itself, hide the destination IP address, so the network would still see where packets are being routed. ECH is therefore complementary to encrypted DNS: DoH addresses the DNS-query leak, ECH addresses the ClientHello/SNI leak, while IP-level metadata remains visible.

## 7. Reflection & Tinkering

The first unexpected problem was the browser configuration. I initially planned to use Chrome for both captures, but Chrome's Secure DNS control said it was disabled on a managed browser. I checked `chrome://policy` because I expected to find a DNS-over-HTTPS policy, but the page reported **No policies set**. Rather than changing the Windows registry or spending time forcing Chrome into a different state, I switched to Firefox and verified that Firefox explicitly reported Cloudflare DoH as active. This gave me a clean way to complete the encrypted-DNS comparison.

A second lesson came from background traffic. My Wireshark capture was not a perfect recording of only NYTimes. It also contained names such as `acrobat.adobe.com`, `optimizationguide-pa.googleapis.com`, and `safebrowsing.googleapis.com`. This made me realize that capturing an interface means capturing all applications using it. I used the timing of the page load and TShark to extract `dns.qry.name` values and de-duplicate them, but I still kept likely background names in the raw evidence and labeled them rather than silently deleting inconvenient data.

The most surprising result was the size and diversity of the DNS footprint. I observed 45 distinct queried hostnames in the capture window, but they rolled up to only 10 owning companies. NYTimes first-party infrastructure accounted for 15 hostnames, while the rest included advertising, audience analytics, market research, consent/identity technology, feedback, ad-security, monitoring, and browser/application background services. The result made the difference between “number of domains” and “number of companies” very concrete.

The DoH experiment also changed my understanding of what encrypted DNS actually protects. After enabling DoH, NYTimes-related names disappeared from ordinary DNS packets, but Wireshark still showed `SNI=www.nytimes.com` in TLS ClientHello and the destination IP `151.101.129.164`. I therefore would not describe DoH as anonymous browsing; it closes one important metadata channel while leaving others.

I used ChatGPT to help interpret packets and suggest domain-to-company mappings. One claim I independently verified was that `doubleclick.net` belongs to Google's advertising infrastructure. Google's own Advertising documentation identifies DoubleClick-branded services and lists `doubleclick.net` among the domains used by its advertising products, so that attribution held up. I also cross-checked the exact `privacymanager.io` LaunchPad hostnames against LiveRamp's own Privacy Manager documentation, which lists `launchpad.privacymanager.io` and `launchpad-wrapper.privacymanager.io` in its implementation examples.

## 8. (Extra credit) Two-Resolver or Cross-Site Comparison

### DoH evidence variant

I used the DoH-evidence stretch variant. The two filtered views show the lookup moving from a DNS-visible channel to an encrypted resolver channel:

**Plain DNS view after DoH:**

```text
Display filter: dns
Result: 8 background packets only
Observed names: c.pki.goog; westus2-2.in.applicationinsights.azure.com
NYTimes-related plaintext DNS names: none
```

**Encrypted resolver view:**

```text
Display filter: ip.addr == 162.159.61.4 && tcp.port == 443
Local host:       192.168.4.60
Remote address:   162.159.61.4
Transport:        TCP destination port 443
Protocol/data:    TLS application data
Firefox setting:  DNS over HTTPS using Cloudflare
```

The DNS information did not cease to exist; Firefox still needed a resolver. Instead, the DNS messages were carried inside encrypted HTTPS traffic to Cloudflare, which is why Wireshark could no longer decode the NYTimes lookup as ordinary DNS while still showing the resolver connection itself.

## Appendix: AI usage

I used ChatGPT for the following tasks:

- explaining the goal of the lab and the privacy model behind plaintext DNS and DoH;
- suggesting Wireshark display filters for `dns`, TLS ClientHello/SNI, destination IP, and resolver traffic;
- suggesting a TShark/PowerShell workflow to extract and de-duplicate `dns.qry.name` values;
- suggesting domain-to-company mappings and helping distinguish likely page traffic from background traffic;
- explaining the trust shift from the ISP/local DNS path to the DoH resolver and the relationship among DoH, SNI, destination IP, and ECH.

Verification performed by me:

1. **AI claim:** `doubleclick.net` is part of Google/Alphabet's advertising infrastructure.  
   **Verification:** I checked Google's official Advertising documentation. It identifies DoubleClick-branded advertising services and lists `doubleclick.net` as one of the domains used by Google's advertising products. The claim was confirmed.

2. **AI claim:** the `launchpad*.privacymanager.io` domains in my capture are associated with LiveRamp.  
   **Verification:** I checked LiveRamp's official Privacy Manager / LaunchPad documentation. Its sample implementation directly references `launchpad.privacymanager.io` and `launchpad-wrapper.privacymanager.io`. The claim was confirmed.

3. **AI interpretation:** DoH should hide the NYTimes DNS names from the ordinary `dns` display while leaving an encrypted resolver connection.  
   **Verification against my own capture:** after enabling Firefox Cloudflare DoH, the `dns` display contained no NYTimes-related plaintext queries, while a TLS/443 connection to the Cloudflare-network address `162.159.61.4` was present. The claim was confirmed by my packet data.
