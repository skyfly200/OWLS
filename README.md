# 🦉 OWLS 🦉 - Open Wireless Lighting Standard

**An open standard for lights that move together in a crowd, over any radio and with no central controller.**

---

## 🌟 The Vision
At big shows, the lights in the crowd usually belong to one company and follow one transmitter. OWLS is an open source project to do it another way. We're building a mesh, a network where every light passes messages to its neighbors. Anyone can join it. The crowd carries the signal, and the crowd is also what you look at.

Our goals are
- Write a standard that lets thousands of lights act together.
- Build the two parts it needs first: how a light finds its place, and how lights send each other messages.
- Document it well enough that artists can put it in their own work.

---

## 🏗️ The Layered Architecture

OWLS has two layers. You can change one without changing the other:

### 1. The Bridged Mesh Layer (The Foundation)
This layer gets messages from one light to the next.
* **Protocol Bridging:** Abstracting the transport layer so that nodes can communicate regardless of the underlying RF protocol (BLE, Wi-Fi, Sub-GHz, etc.).
* **Relative Localization:** Developing models for nodes to determine their physical coordinates within a crowd (e.g., using RSSI, Time-of-Flight, or neighbor-density) without relying on GPS or external anchors.
* **Telemetry:** Reports back how many lights are out there and how fast messages move. The Conductor, the person running the show, can see how precise an effect can be.


### 2. The OWLS Application Layer
This layer is the shared language the lights speak. 
* **Spatial Addressing:** Sending commands to physical areas (e.g., "All nodes in the North-East quadrant") rather than specific device IDs.
* **Coordination Patterns:** Defining how the mesh executes complex, multi-node behaviors like waves, pulses, and gradients.
* **Permissioned Authority:** A weighted consensus model that balances individual agency with "Conductor" (Artist) overrides for synchronized show moments.

---

## 🧪 Open Challenges & Collaboration
We are in the **Concept & Proof of Concept** phase. We are seeking input from engineers, researchers, and creative technologists on the following:

* **High-Density Scaling:** How do we maintain mesh stability with 20,000+ active nodes in a single stadium?
* **Efficient Localization Math:** What are the most computationally "cheap" ways for a low-power node to calculate its relative position in 3D space?
* **Standardization:** How do we define the bridge so that disparate hardware types can seamlessly join the same "swarm"?
* **Simplicity:** How do we make the experience for the user as simple as possible when they want to join a "swarm"?

---

## 🤝 Join the Swarm
Want to help? Here's where to start.

* **Contribute:** Check out [Issues](../../issues) and [Projects](../../projects) to help define the initial spec.
* **Build:** Help us develop the first reference implementations for the Bridged Mesh Layer.

---

## 📜 License
Project OWLS is licensed under the [MIT License](LICENSE).
