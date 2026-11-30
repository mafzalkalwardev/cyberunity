# Project status

type: web
repo: https://github.com/mafzalkalwardev/cyberunity
live: https://cyberunity.89.168.127.135.nip.io/vnc.html

- [x] 0 intake done
- [x] 1 docs done
- [x] 2 github done
- [ ] 3 issues
- [ ] 4 backend
- [ ] 5 frontend
- [ ] 6 review
- [ ] 7 media
- [ ] 8 readme
- [ ] 9 ship
- [ ] 10 closeout

## Notes

- 2026-11-30 — Name cyberunity. One-line idea: a field desk that merges two cyber-range networks, ranks attack paths, and shows what a patch changes.
- The Indus VPS browser for this project is separate from Laneora. Display :98, VNC 5902, and noVNC 6081 belong to Routelix and were left running. This project uses display :97, CDP 127.0.0.1:9335, VNC 127.0.0.1:5903, and noVNC 127.0.0.1:6082. The SSH tunnel maps local 6081 to remote 6082.
- WireGuard wg1 is inside network namespace `cyberunity` with Table=off. The host default route stays on enp0s6. Laneora stays on wg0.
- The VNC password is not stored in this repository.
- 2026-11-30 — README.md added before phase 8's screenshots. Image lines are omitted until those files exist. Site metadata waits for the planner pages.
- 2026-11-30 — Logo is `docs/media/logo.png`, `docs/media/logo.svg`, and `docs/media/og.png`. App icon is `app/icon.png`. Phone, desktop, GIF, and demo video are still absent because the planner UI is not built.
