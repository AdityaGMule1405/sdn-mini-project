# SDN Mini Project: Ryu Controller with Mininet (OpenFlow 1.3)

## Objective
Implement and test a simple SDN learning-switch controller using **Ryu** and **Mininet**.

## Tools & Environment
- Mininet VM (Ubuntu 20.04.1 LTS)
- Mininet 2.3.0
- Ryu 4.30
- Open vSwitch (OpenFlow 1.3)
- VirtualBox

## Topology Used
Linear topology with 3 switches and 3 hosts:

- Switches: `s1 -- s2 -- s3`
- Hosts: `h1` connected to `s1`, `h2` to `s2`, `h3` to `s3`

Command used:
```bash
sudo mn --topo linear,3 --mac --switch ovsk,protocols=OpenFlow13 --controller remote
```

## Controller Implementation
File: `simple_controller.py`

The controller does:
1. Installs a **table-miss** flow entry (priority 0) to send unknown packets to controller.
2. Handles `PacketIn` events.
3. Learns `MAC -> ingress port` mapping.
4. Installs unicast forwarding rules (priority 1) for known destinations.

## How to Run

### Terminal 1 (Ryu)
```bash
ryu-manager ~/simple_controller.py
```

### Terminal 2 (Mininet)
```bash
sudo mn --topo linear,3 --mac --switch ovsk,protocols=OpenFlow13 --controller remote
```

In Mininet CLI:
```bash
pingall
sh ovs-ofctl -O OpenFlow13 dump-flows s1
sh ovs-ofctl -O OpenFlow13 dump-flows s2
sh ovs-ofctl -O OpenFlow13 dump-flows s3
exit
```

Cleanup:
```bash
sudo mn -c
```

## Results
- `pingall` output: **0% dropped (6/6 received)**.
- Flow tables on `s1`, `s2`, and `s3` showed:
  - table-miss rule with `actions=CONTROLLER:65535`
  - learned forwarding rules with `priority=1` and output actions.

This verifies successful SDN control-plane and data-plane operation.

## Repository Contents
- `simple_controller.py` - Ryu learning switch controller
- `README.md` - Project documentation
- `report.pdf` - Final submitted report (to be added)

## Conclusion
The project successfully demonstrates SDN behavior using Ryu and Mininet:
centralized control, dynamic flow installation, and correct host-to-host communication across multi-switch topology.
