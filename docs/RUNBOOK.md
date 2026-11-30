# Run

## Requirements

A current desktop browser for the planner. The operator browser on the VPS is already installed.

## Setup

Clone the repo after it is published. No secrets are required for the sample planner.

## Develop

Phase 4 adds the core and the `dev` script. Until then there is no application server.

## Test

Phase 4 adds `npm test`.

## Build

Phase 4 adds `npm run build`.

## Deploy

Not deployed. The operator browser is the part that is already running.

From this PC:

```
ssh -N -L 6081:127.0.0.1:6082 ubuntu@89.168.127.135
```

Then open http://127.0.0.1:6081/vnc.html

The server listens on 127.0.0.1:6082 because Routelix already owns 6081. The tunnel above is what makes the local URL port 6081.

The VNC password is on the server in `/root/cyberunity-vnc.password`. It is not in git.

CDP for this browser is 127.0.0.1:9335 on the server. Laneora remains on 9334.

## Environment

The app has no environment file yet.
