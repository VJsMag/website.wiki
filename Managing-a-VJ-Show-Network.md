A show network carries several conversations at once. A generator sends video to a mixer, a console sends fixture levels, and applications announce which sources they provide. Document those conversations as sender, receiver, protocol, and expected load. That gives the operator something concrete to check when a device appears in a list but its picture or control data fails to arrive.

## Start with an address plan

For a small network assigned to this production, the following example uses `192.168.50.0/24`, with mask `255.255.255.0`. Confirm that the venue has allocated this range before adopting it. In this subnet, `.0` identifies the network and `.255` is its broadcast address. Equipment receives individual host addresses.

| Device or allocation | Example address |
| --- | --- |
| Router and DHCP server | 192.168.50.1 |
| Managed switch administration | 192.168.50.2 |
| VJ mixer | 192.168.50.10 |
| Recording computer | 192.168.50.11 |
| Generative computer | 192.168.50.12 |
| Network camera | 192.168.50.13 |
| Lighting console | 192.168.50.20 |
| Pixel controller | 192.168.50.30 |
| DHCP pool for visiting clients | 192.168.50.100–149 |

Configure the listed production addresses manually and keep them outside the dynamic pool. A DHCP reservation is another way to give a client a predictable address, tied to its identity at the server. Use the chosen server's reservation and exclusion controls consistently. Microsoft documents reservations and exclusions as distinct scope features. [Microsoft DHCP scopes](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-scopes)

Record the network interface and switch port beside each device. Use the router's address as the gateway where traffic needs to leave this subnet. Devices communicating directly within the subnet use their local route. Confirm that the actual Art-Net controller and node support the configured custom addressing.

## Check duplicate addresses and interface choices

Compare each device's displayed address and mask with the plan. Duplicate IP addresses can disrupt communication, and the subnet mask determines whether a destination is local. Record the device's interface identity alongside its address so a replacement laptop or adapter is recognizable. [ETC network definitions](https://support.etcconnect.com/ETC/Networking/General/Network_Definitions)

If a device appears intermittently, inspect the DHCP lease list, static settings, and switch records with the network operator. During rehearsal, disconnect the suspected duplicate individually and repeat the observation. Check which wired or wireless interface each application uses, especially after docking or changing an adapter.

## Identify discovery and data traffic

NDI's usual local discovery uses mDNS multicast, with IPv4 address `224.0.0.251` and UDP port 5353. Seeing a source name establishes that discovery information arrived. Test a moving picture to establish delivery of the media. [NDI mDNS documentation](https://docs.ndi.video/all/getting-started/white-paper/discovery-and-registration/mdns)

NDI media transport depends on the implementation and configuration. Its SDK documentation describes Reliable UDP as the default from NDI 5, with multicast sending disabled by default and separate controls for other transports. Record the mode actually negotiated or configured in the applications used for the show. [NDI transport configuration](https://docs.ndi.video/all/developing-with-ndi/sdk/configuration-files)

Art-Net also has different packet roles. **ArtPoll** performs discovery through its specified polling modes, including directed broadcast and targeted unicast. The current Art-Net 4 specification requires **ArtDmx** level data to be unicast to subscribed receivers. Verify those packet types separately when diagnosing an Art-Net route. [Art-Net 4 specification](https://art-net.org.uk/downloads/art-net.pdf)

For **sACN**, each multicast universe has a corresponding multicast destination. Unicast transmission is also supported by some implementations. Record the console's selected mode and the receiver's subscribed universe. On a managed multicast network, check IGMP membership and the active querier with its operator. A switch configuration needs to preserve the intended subscriptions through receiver reconnections. [ETC network definitions](https://support.etcconnect.com/ETC/Networking/General/Network_Definitions)

## Budget each busy link

NDI's bandwidth guide gives up to approximately 150 Mb/s for a typical 1080p60 stream in its described workflow. Treat that as a planning reference. NDI variants, image content, and implementation choices affect actual traffic, so measure the selected format under show conditions. [NDI bandwidth guidance](https://docs.ndi.video/all/getting-started/white-paper/bandwidth)

Suppose the generator at `.12` and camera at `.13` each send one such feed to both the mixer at `.10` and recorder at `.11`, using separate unicast deliveries. Using 150 Mb/s as the estimate, each sender transmits about 300 Mb/s, and each receiver receives about 300 Mb/s. The four deliveries total 600 Mb/s of video payload across their respective routes.

Mark any shared uplink on the network drawing and add the flows that cross it in each direction. Include previews and recording subscribers in that count. A nominal 1 Gb/s link needs headroom for overhead, traffic peaks, and other production activity. Observe the busiest sequence with every intended subscriber connected, then retain the measured results with the address plan.

## Make application permissions specific

When discovery works but media fails, check the application's network permissions and relevant firewall rules with the network operator. NDI documents different ports for mDNS, Discovery Server, and media transports. Review the requirements for the exact versions and transport in use, then make a targeted configuration change and repeat the same test. [NDI network ports](https://docs.ndi.video/all/getting-started/white-paper/ndi-related-network-ports)

For Art-Net or sACN, inspect the intended sender, destination, universe, and receiver state. A successful ping can help establish one form of reachability. Confirm the actual application data and its visible effect as the acceptance check.

## Rehearse reconnection deliberately

Schedule a test window and put the affected destination into its agreed fallback. Restart one sender, then one receiver, recording how long discovery and usable output take to return. Disconnect and reconnect one endpoint's network link and verify its address, selected source, and output state afterward.

For multicast routes, repeat the test after a receiver has remained disconnected long enough for the network's membership timers to matter. Ask the network operator to confirm renewed membership. For lighting destinations, have the console operator verify ownership and the expected loss-of-data behavior throughout.

Finish with the show applications running together. Save addresses, masks, interface choices, switch ports, protocol modes, subscribed universes, measured load, and recovery steps. Label the configuration revision so the next operator can distinguish the tested setup from later changes.

## Sources

- [Microsoft DHCP scopes](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-scopes)
- [ETC network definitions](https://support.etcconnect.com/ETC/Networking/General/Network_Definitions)
- [NDI mDNS documentation](https://docs.ndi.video/all/getting-started/white-paper/discovery-and-registration/mdns)
- [NDI transport configuration](https://docs.ndi.video/all/developing-with-ndi/sdk/configuration-files)
- [Art-Net 4 specification](https://art-net.org.uk/downloads/art-net.pdf)
- [NDI bandwidth guidance](https://docs.ndi.video/all/getting-started/white-paper/bandwidth)
- [NDI network ports](https://docs.ndi.video/all/getting-started/white-paper/ndi-related-network-ports)

## Continue learning

[Wiki home](https://github.com/VJsMag/website/wiki) · [Sharing Video with Spout Syphon and NDI](https://github.com/VJsMag/website/wiki/Sharing-Video-with-Spout-Syphon-and-NDI) · [MIDI and OSC Performance Controls](https://github.com/VJsMag/website/wiki/MIDI-and-OSC-Performance-Controls)
