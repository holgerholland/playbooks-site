# We Create Future Playbooks – Olfi

Statische Website für https://playbooks.worldcleanup.org

- `index.html` – Landingpage
- `playbook/` – die vier interaktiven Olfi-Missionen (Klima, Recycling, World Cleanup Day, Digital Cleanup)
- `5s-tool/` – 5S-Digital-Arbeitsblatt zum Digital Cleanup Day

Deployment: nginx (Coolify) mit Bind-Mount `/data/playbooks` auf dem worldcleanup.org-Server.
Update auf dem Server: `git -C /data/playbooks pull`

Ein Projekt von Let's Do It Germany e. V. / World Cleanup Institute (WCI).
Fotos: J.-P. Assandri / World Cleanup Day Germany.
