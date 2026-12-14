# 車站人流模擬 Station Crowd Flow

Agent-based pedestrian simulation using the Helbing social force model: driving force toward each traveller's target, exponential pedestrian–pedestrian repulsion, wall repulsion and granular body contact. Scenarios: alighting, boarding, bidirectional mixed flow, and emergency evacuation on a 64 m platform with two exit gates (bottleneck). Live metrics: mean speed, bottleneck density, exit specific flow, and a teaching estimate of clearance time.

Single self-contained `index.html`, zero external dependencies, zh-Hant UI, mobile-first. Core logic exposed as `window.__app` (`socialForce`, `createSim`, `stepSim`, `evacuationEstimate`, …).

Disclaimer: non-profit educational teaching model; parameters and evacuation estimates are approximations, not a safety assessment for any real station.
