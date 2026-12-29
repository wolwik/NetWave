# NetWave
![Status](https://img.shields.io/badge/status-in%20development-yellow)

**An interactive network traffic visualization and analysis tool.**

NetWave is an ongoing bachelor's thesis project focused on making network communication easier to explore and understand through interactive visualizations.

The project aims to provide an alternative way of examining network traffic by transforming packet-level data into a visual representation of communication between devices. Instead of relying solely on traditional packet lists and textual protocol analysis, NetWave explores how visual interaction can help users understand the relationships and sequences behind network communication.

## Motivation

Understanding network traffic can be challenging, especially for people who are new to computer networking. Although tools such as Wireshark provide extensive packet inspection and analysis capabilities, interpreting large amounts of raw packet data requires familiarity with networking concepts and the tools themselves.

NetWave explores a more visual and exploratory approach to network traffic analysis. The goal is to help users move beyond individual packet inspection and develop a better understanding of how devices communicate and how individual packets form larger communication flows.

## Project Goals

- **Real-time visualization** – represent captured network traffic as it occurs.
- **Connection exploration** – visualize communication relationships between network devices and IP addresses.
- **Packet inspection** – allow users to interact with individual packets and explore their details.
- **Communication tracing** – make it possible to follow communication between selected devices.
- **Interactive exploration** – provide visual feedback that helps users understand network activity and experiment with network communication.

## Planned Features

The following features are part of the current project concept and may evolve during development.

- Live network traffic capture and `.pcap` file playback.
- Visual representation of network devices and their communication.
- Animated packet flows between network endpoints.
- Interactive packet inspection and header information.
- Filtering and exploring communication between selected IP addresses and protocols.
- Timeline-based exploration of captured network activity.

## Technology Stack

The architecture separates low-level packet capture and parsing from an interactive web-based visualization layer, connected via a real-time WebSocket stream.

| Layer                     | Technology                                                                                    | Purpose                                                                                            |
| ------------------------- | --------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| **Backend & Capture**     | **Python** + **FastAPI** + **Scapy** (optionally **dpkt** / **PyShark** for `.pcap` analysis) | Live interface capture (`libpcap`/`Npcap`), protocol parsing, flow aggregation, and WebSocket API. |
| **Real-time Transport**   | **WebSockets** + JSON                                                                         | Streaming packet metadata, host graphs, and timeline updates to the client.                        |
| **Frontend**              | **React** + **TypeScript** + **Vite**                                                         | Responsive UI, state management, and interactive packet inspector panels.                          |
| **Visualization**         | **D3.js** / **HTML5 Canvas**                                                                  | Interactive network topology graph, animated packet flows, and timeline scrubber.                  |
| **Development & Testing** | **pytest**, **Wireshark** (`.pcap` datasets)                                                  | Reproducible replay of traffic captures and parser validation.                                     |

## Research and Inspiration

The project draws inspiration from existing network analysis and visualization tools, including:

- [Wireshark](https://www.wireshark.org/) – packet capture and protocol analysis.
- [VisNet](https://github.com/visnet) – visual exploration of network traffic.
- [EtherApe](https://etherape.sourceforge.net/) – graphical representation of network traffic and host relationships.
- [ntop](https://www.ntop.org/) – network monitoring and traffic analysis.

These tools provide different approaches to examining network activity and serve as a reference point for the design and functionality of NetWave.

## Development Status

<details>
<summary>Current progress</summary>

- [x] Project concept and initial scope
- [x] Initial research into existing network visualization tools
- [x] System architecture and technology selection
- [ ] Network traffic capture implementation
- [ ] Packet processing and WebSocket streaming
- [ ] Interactive visualization
- [ ] Testing and evaluation

</details>

NetWave is currently transitioning from the design phase to implementation. Features described above represent planned functionality and may change during development.

## Project Information

|                |                                   |
| -------------- | --------------------------------- |
| Project        | NetWave                           |
| Type           | Bachelor's thesis project         |
| University     | Jagiellonian University           |
| Field of study | Electronic Information Processing |
| Status         | In development                    |
| Year           | 2026–2027                         |

---

_NetWave aims to make network traffic not only observable, but understandable._
