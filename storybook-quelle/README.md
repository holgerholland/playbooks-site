# Storybook-Quelle

`olfi-storybook.html` ist die Druckvorlage für `playbook/material/Olfi-Storybook.pdf`.

Neu bauen (benötigt weasyprint + Fonts Patrick Hand / Nunito als TTF in ~/.fonts,
Bildpfade in der HTML auf dieses Repo anpassen):

    python3 -c "import weasyprint; weasyprint.HTML('olfi-storybook.html').write_pdf('Olfi-Storybook.pdf')"

Die beiden PNGs sind freigestellte Varianten von `playbook/img/m3-herz.jpg` und
`playbook/img/m3-quizmaster.jpg`. Nach Änderungen die Versionsnummer der Links
(`Olfi-Storybook.pdf?v=N`) in allen fünf HTML-Seiten erhöhen (Cloudflare-Cache).
