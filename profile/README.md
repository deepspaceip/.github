# Internet Protocol Suite for Deep Space Networking
This set of repositories contains various tools, simulation results and references about the use of the Internet Protocol suite for deep space networking. See more information at: [https://deepspaceip.github.io](https://deepspaceip.github.io) (not updated since a while) and [IETF TIPTOP working group](https://datatracker.ietf.org/group/tiptop/about/).

## Deep Space IP Toolkit(DIPT)
DIPT is the set of software tools used for simulating and implementing IP in deep space. It consists of:

- [DIPT IP packet buffering/store and forward](https://github.com/deepspaceip/dipt-ip-store-forward): an IP forwarder implementation that stores packet when the destination route is not available, because of intermittence for example, instead of dropping the packet. This implements section 4.1 of [draft-ietf-tiptop-ip-architecture](https://datatracker.ietf.org/doc/draft-ietf-tiptop-ip-architecture/).
- [DIPT QUIC Workbench](https://github.com/deepspaceip/dipt-quic-workbench): a simulator of networks and links events using a profiled QUIC for deep space
- [DIPT SCHC Implementation](https://github.com/deepspaceip/dipt-schc-tap): An implementation of the [Static Context Header Compression(SCHC)](https://datatracker.ietf.org/group/schc/about/) protocol to use on deep space links
- [DIPT HTTP Implementation](https://github.com/deepspaceip/dipt-http): An HTTP client and server implementation, using two different QUIC stacks (Quinn and Quiche) over deep space profiled QUIC
- [DIPT Netconf Proxy over QUIC Implementation](https://github.com/deepspaceip/dipt-netconf-over-quic-proxy): an implementation of a netconf proxy over QUIC enabling netconf over deep space links. This implements [draft-ietf-netconf-over-quic](https://datatracker.ietf.org/doc/draft-ietf-netconf-over-quic/).

## Deep Space Profiled Forks
Forks of existing protocol implementations, modified with deep space profiles and tested over deep space scenarios:

- [Deepspace Quiche](https://github.com/deepspaceip/deepspace-quiche): A fork of the Quiche QUIC stack, modified by adding a noop congestion controller. Tested successfully against Quinn over deep space scenarios. Note that since this fork, an open-loop rate-based congestion controller has been implemented and merged into Quiche which should provide similar results: see: CongestionWindowUnchecked congestion controller, with set_max_pacing_rate.
- [Deepspace Swift Network Evolution (Apple QUIC implementation)](https://github.com/deepspaceip/dipt-swift-network-evolution): A fork of Apple's Swift Network Evolution QUIC stack, modified by exposing initial_rtt and initial_mtu APIs and fixing a network receiving bug. Tested successfully against Quinn and Quiche over deep space scenarios.
- [Deepspace NGINX](https://github.com/deepspaceip/dipt-nginx/tree/feature/quic-initial-rtt) A fork of NGINX, modified by exposing initial_rtt in the QUIC configuration.
- [Deepspace Linux Kernel QUIC](https://github.com/deepspaceip/dipt-linux-kernel-quic): A fork of the Linux kernel QUIC implementation, modified by removing the 6 second limit on initial_rtt and on RTT samples (branch [`feature/initial-rtt-limit`](https://github.com/deepspaceip/dipt-linux-kernel-quic/tree/feature/initial-rtt-limit)) and by making the Retry token lifetime follow initial_rtt (branch [`feature/retry-token-lifetime`](https://github.com/deepspaceip/dipt-linux-kernel-quic/tree/feature/retry-token-lifetime)). Tested successfully over emulated paths with RTTs up to 20 minutes.
- [Deepspace Net-SNMP](https://github.com/deepspaceip/net-snmp): A fork of the Net-SNMP implementation of the SNMP network management protocol, modified to make the SNMPv3 USM timeliness window (fixed at 150 seconds by RFC 3414, which structurally rejects every authenticated message once the round-trip time exceeds it) a runtime configuration option (`--usmTimeWindow` on all client tools, `[snmp] usmTimeWindow` in snmpd.conf). Tested successfully over an emulated Earth-Mars link (8-minute RTT).

## Deep Space IP Simulations

- [QUIC in Deepspace Simulations](https://github.com/deepspaceip/deepspace-ip-simulations): Simulations of QUIC in various deepspace scenarios, such as Moon, Mars, cruising spacecraft, with or without intermittence (aka orbiters), measuring/setting various QUIC configuration parameters under various conditions, including packet loss, bandwidth, ... These used the [DIPT QUIC Workbench](https://github.com/deepspaceip/dipt-quic-workbench) simulator.

## Deep Space Readiness of some QUIC Stacks
A [list of some QUIC stacks](https://github.com/deepspaceip/dipt-quic-stacks-for-deep-space) that we have used or investigated for Deep Space readiness. 

## Contact 
- [info@deepspaceip.net](https://datatracker.ietf.org/group/tiptop/about/)
- discord channel: send email to get an invite
