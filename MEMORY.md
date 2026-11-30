# Memory

## Decisions

- 2026-11-30 — Project name cyberunity — the planner for federated cyber-range scenarios.
- 2026-11-30 — Browser on the Indus VPS is a separate Linux user, profile, display :97, and network namespace. Laneora keeps :99, CDP 9334, VNC 5901, noVNC 6080, proxy 8888, and wg0. Routelix keeps :98, VNC 5902, and noVNC 6081.
- 2026-11-30 — wg1 uses Table=off, MTU 1280, and no host DNS. The tunnel address overlaps wg0, so wg1 stays inside namespace `cyberunity`. The host default route stays on enp0s6.
- 2026-11-30 — The Denver conf file had a placeholder private key. wg1 reuses the Surfshark identity already installed for wg0. The key is not written here.

## Stack

- Not chosen yet. Phase 4 picks the free web stack.

## Paid later

- A public DNS name and certificate for a CyberUnity site — not required to use the browser.
