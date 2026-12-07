# Mission Manager

Mission Manager is the operator console for the `husky` patrol robot. It shows a live map built from the site's Lanelet2 road network, with the robot, the IoT towers and the anomalies those towers detect. Operators draw patrol missions on the map. Each waypoint snaps onto a lane, and the route between waypoints follows the lanelet graph. A mission can repeat a fixed number of times or loop forever, and the operator starts, pauses, resumes and cancels it from the panel on the right while the backend sends the robot one goal at a time. When a tower reports an anomaly, the operator can pull the robot off its route to investigate. The operator watches the robot's and the tower's camera feeds, records a verdict that goes back to the anomaly detector, and the robot returns to its mission. The backend is FastAPI and the frontend is React with MapLibre. Robots, towers and the anomaly detector communicate over Zenoh, and everything runs under Docker Compose.

<p align="center">
  <img src="assets/images/system-overview.png" alt="Mission Manager: a running patrol mission, the robot, an IoT tower and an anomaly on the map, with the mission and anomaly cards on the right" width="90%">
</p>

## Architecture

The browser sends commands over REST and receives all live state, plus camera signaling, over a single WebSocket. Camera video itself travels over WebRTC between the device and the browser and never passes through the backend. Only the backend talks to Zenoh: the gateway turns device and anomaly messages into registry updates, and mission drive and investigation send robot goals back out through it. The map server computes every route and waypoint snap from the Lanelet2 map. Missions, maps and the heatmap are files in `backend/storage/`, and every closed anomaly is appended to the heatmap's `real.jsonl`. A background monitor marks devices offline, stops autonomy when the robot is lost, and expires stale anomalies.

<p align="center">
  <img src="assets/images/system-architecture.png" alt="System architecture: browser, FastAPI backend, zenohd, and the robot, IoT towers and anomaly detection" width="90%">
</p>

On site, everything shares one LAN, `192.168.0.0/24`. Router A is the primary router and DHCP server. Router B runs in access point mode over an Ethernet backhaul and serves the Husky and IoT Tower 02 over Wi-Fi. The Mission Manager machine runs the backend, the frontend and zenohd. It also serves its clock to the devices over NTP (UDP 123), so timestamps from the Husky (Orin NX) and the two towers (Orin Nano and Spark) agree with Mission Manager's even without internet. The route map on the right shows the Husky's ping round trip along its patrol at the demo site: it stays under 100 ms almost everywhere, with a few isolated spikes. The full measurements are in [tools/README.md](tools/README.md#network-measurements).

<p align="center">
  <img src="assets/images/network.png" alt="Network topology: two TP-Link AX21 routers, the 192.168.0.0/24 LAN, Mission Manager, two IoT towers and the Husky" width="52%">
  &nbsp;
  <img src="assets/images/netperf-coverage.png" alt="Husky ping RTT along the patrol route" width="44%">
</p>

## Mission Planning

The operator opens the editor from the mission card, names the mission and clicks the map to add waypoints. Each click snaps onto the nearest lane, and a click off the drivable area is rejected. The route between waypoints follows the lanelet graph and is checked automatically as the mission changes, so the panel shows its length per loop before anything is saved. Each waypoint can have its own dwell time, and the whole mission runs a set number of loops or loops forever.

<p align="center">
  <img src="assets/images/mission-create-editor.png" alt="Mission editor: three waypoints on the upper loop, the route preview and the network heatmap under the lanes" width="90%">
</p>

Under the lanes, the editor draws a heatmap of past anomalies, so patrols can cover the places where incidents happen. Each event $i$ is weighted by its verdict $v(r_i)$, its type $\tau(T_i)$, the detector's confidence $c_i$ (only while nobody has verified it, $r_i \in C$) and its age $a_i$ in days, with a half-life of $h = 7$ days:

```math
w_i = v(r_i)\,\tau(T_i)\,c_i^{\,[r_i \in C]}\,2^{-a_i / h}
```

The heat at a point $s$ is the weighted sum of one Gaussian per event, and it is drawn on a fixed linear scale, so the same color means the same heat on every day:

```math
H(s) = \sum_i w_i \exp\left(-\frac{\lVert s - s_i \rVert^2}{2\sigma^2}\right), \qquad
I(s) = \min\left(1,\ \frac{H(s)}{H_\text{full}}\right), \qquad \sigma = 4\ \text{m},\ H_\text{full} = 4
```
<p align="center">
  <img src="assets/images/heatmap-nsh-fvd.png" alt="Anomaly heatmap on the nsh map: the baseline on the left, baseline plus real anomalies on the right" width="80%">
</p>

A fresh true positive adds exactly 1 to $H$ at its own location, so verifying an anomaly as true makes that spot visibly redder the next time the editor opens. The baseline is a simulated month of history, and real events are added as anomalies close. The model, the baseline simulation and the /dev tools to tune them are described in [backend/core/heatmap/README.md](backend/core/heatmap/README.md).

## State Machines

The mission (left) and the investigation (right) are two separate state machines. While an investigation is active, it controls the robot: mission drive sends no goals, and mission commands return 409. There is no home position, so Cancel stops the robot where it is. Starting or rejoining a mission uses the closest waypoint by lanelet route distance, while waypoint 1 still marks where each loop starts and ends. The verdict is committed when the robot leaves the anomaly: TRUE and FALSE close the anomaly and send feedback, UNCLEAR keeps it on the map, and Cancel or a lost robot records nothing. A robot that stays offline for 10 s drops both the investigation and the mission to idle, and nothing resumes on its own when it comes back.

<p align="center">
  <img src="assets/images/sm-mission.png" alt="Mission state machine: Not ready, Ready, Running, Paused" width="47%">
  &nbsp;
  <img src="assets/images/sm-investigate.png" alt="Investigation state machine: En route, On site" width="42%">
</p>

## Investigation

When a tower reports an anomaly, it appears on the map next to the tower that saw it, with a countdown ring for the time it stays alive without a refresh. Clicking it opens the anomaly card, and clicking the tower in the list flies the map to it. **Investigate** suspends the mission and sends the robot to the closest place on the lanes where it can see the anomaly. The map zooms out to show the whole route, drawn in yellow, and the robot's pill counts down the distance left.

<p align="center">
  <img src="assets/images/demo-zoom-investigate.gif" alt="The operator selects an anomaly, zooms to the tower and starts an investigation; the map zooms out to show the robot's route to the anomaly" width="90%">
</p>

On arrival, the verification window opens. The operator can switch between the robot's cameras and the source tower's camera, all streamed over WebRTC, and picks TRUE, FALSE or UNCLEAR. The verdict is saved as a draft until the operator submits it. Then it goes back to the anomaly detector, and the robot resumes its mission. This frame is from the FVD Encore demo, looking through the iot-02 source camera with the Husky on site at the left.

<p align="center">
  <img src="assets/images/verify-window.png" alt="Verification window at the FVD demo: the iot-02 source camera, the anomaly details and the TRUE / FALSE / UNCLEAR verdict buttons" width="90%">
</p>
