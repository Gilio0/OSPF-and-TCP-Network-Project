# OSPF and TCP Network Project

This project uses the **CORE (Common Open Research Emulator) Network Emulator** to model a routed computer network and provide a test environment for studying **OSPF routing** and **TCP communication/performance**.

The main simulation scenario is stored in `Project_OSPF_TCP.imn`. It defines the network nodes, their interfaces and IP addresses, interconnecting links, link characteristics, and a TCP traffic flow between two end hosts.

## Project Objectives

The topology is intended to support practical experiments with:

- Dynamic routing using OSPF across a multi-router topology.
- End-to-end TCP communication between hosts connected through different routers.
- The effect of network paths and link characteristics on traffic delivery and performance.
- Observing and troubleshooting network behavior using the Linux-based nodes and network-analysis tools described in the accompanying lab documents.

The repository also includes the project specification and CORE lab documentation.

## Network Topology

The CORE scenario contains:

- **8 router nodes:** `n1`, `n2`, `n3`, `n4`, `n5`, `n6`, `n9`, and `n11`.
- **3 end-host nodes:** `n7`, `n8`, and `n10`.
- **11 router-to-router links** and **3 host access links**.
- IPv4 interface addressing using `/24` networks.
- IPv6 interface addressing using `/64` networks.
- Configured link bandwidths of **10 Mbps** and **100 Mbps**, along with link-delay parameters.

The scenario also contains a TCP traffic definition from host `n8` to host `n7`, which provides an end-to-end traffic path through the emulated network.

> **Configuration note:** The `.imn` file defines the topology, interface addressing, and link properties. It does not contain a complete set of OSPF router commands. OSPF setup and the associated experiments are performed within the emulated router nodes as required by the project.

## Repository Contents

| File | Description |
| --- | --- |
| `Project_OSPF_TCP.imn` | CORE network scenario containing the routers, hosts, IP addressing, links, and TCP traffic definition. |
| `Networks2024_Project_3_16.pdf` | Computer Networks project specification. |
| `Introduction Document.pdf` | Introduction to the virtual networking project and lab environment. |
| `Virtual Networks Lab using LinuxandtheCORENetwork Emulator.pdf` | Guide to the Linux and CORE Network Emulator lab environment. |

## Environment and Tools

- **CORE Network Emulator** - to load, run, and inspect the network topology.
- **Linux-based virtual nodes** - to access hosts and router command-line environments.
- **OSPF router configuration tools** - to configure and inspect routing in the emulated routers.
- **TCP traffic and packet-analysis tools** - to generate traffic and study communication behavior. Refer to the included project and lab documents for the required setup and workflow.

## How to Run the Topology

1. Prepare the CORE virtual networking environment using the included introduction and lab-guide PDFs.
2. Open CORE Network Emulator.
3. Load `Project_OSPF_TCP.imn`.
4. Start the emulation session.
5. Open the router and host consoles to configure routing and run the experiments described in the project specification.
6. Generate or inspect TCP traffic between the end hosts and analyze the resulting network behavior.

The exact OSPF commands and experiment procedure should follow the included project specification and the router environment supplied with the lab.

## Learning Outcomes

This project provides hands-on practice with:

- Building and inspecting a multi-router network topology.
- IPv4 and IPv6 interface addressing.
- OSPF routing concepts and router configuration.
- TCP communication across a routed network.
- Understanding how link properties and routing paths can affect network traffic.
- Using a network emulator and Linux-based troubleshooting tools.

## Notes

The repository contains the CORE topology and its supporting course documents. It does not currently include separate source-code implementations, automated test scripts, or a report of measured performance results.
