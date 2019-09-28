### Commands to configure PAT with explanation so you can do it in future!
Configure Router Interfaces

On Router 1: FE 0/0 192.168.0.1/24 and Serial 0/0/0 30.0.0.1/8

On Router 2: FE 0/0 20.0.0.1/8 and Serial 0/0/0 30.0.0.2/8

Configure Routing

On Router 1: Set the Default Route (or Gateway of Last Resort) to Router 2

ip route 0.0.0.0 0.0.0.0 30.0.0.2

### Using Simulation Mode and protocol filters in Packet Tracer

- Enable simulation mode on bottom right of screen
- Configure simulation mode in side panel
- Filter packets according to simulation