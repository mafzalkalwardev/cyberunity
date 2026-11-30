# Architecture

The planner runs in the browser. A planner loads two network JSON files and a vulnerability list. A small core joins the nodes, scores paths, and applies a patch. The page draws the joined range and the ledger. There is no database in the first slice.

Tests for the join, the path score, and the patch live next to that core once phase 4 adds it.

The operator's Chromium is a separate process on the Indus VPS. It runs as `cyberunity-chrome` with profile `/opt/cyberunity-chrome/profile`, on X display `:97`, inside network namespace `cyberunity`. That namespace owns WireGuard `wg1`. The host default route is not the tunnel.

Laneora's Chromium, proxy, and `wg0` are a different user and a different namespace. They are not part of this process.
