# FleetTrack — local-first PWA

## GitHub Pages setup
1. Create a new GitHub repository named `fleettrack`.
2. Extract this ZIP. Upload the contents (not the enclosing folder) to the repository root and commit to `main`.
3. Settings > Pages > Build and deployment > Deploy from a branch > main / (root) > Save.
4. Open the URL shown in Pages, usually `https://YOUR-USERNAME.github.io/fleettrack/`.
5. iPhone/iPad: Safari > Share > Add to Home Screen. Mac: Safari > File > Add to Dock (macOS Sonoma or later). Android: Chrome > Install app or Add to Home screen. Windows: Edge or Chrome > Install app when available.

## Test
Open Technician, select Truck 024, enter a name, check Engine oil & filter and complete. Its countdown resets to 100%. Open Operator, increase mileage and hours, submit, and inspect the Work queue. Reload to verify local persistence. Export a JSON backup in Settings. To start empty, use Settings > Start empty fleet. Use fictional data for testing. GitHub Pages is for the demo, not commercial SaaS hosting.

## Scope
Static local-first app, no build step. Browser localStorage persists data on that browser/origin only. No cloud synchronization, secure roles, OCR, or retained photos. Camera selection/preview depends on browser support. Offline shell is cached after a successful online load; backups are essential. Do not use as the sole safety/compliance record. Device testing and production backend integration are still required.
