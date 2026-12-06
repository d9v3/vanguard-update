# Vanguard — published versions

This repository only holds the published programs of Vanguard (security check and repair kit for PCs and home
networks), so that Vanguard can update itself without its USB key. The source code lives in [d9v3/vanguard](https://github.com/d9v3/vanguard).

Each release has the two programs (`vanguard-windows-x86_64.exe`, `vanguard-linux-x86_64`), their optional windows
(`vanguard-fenetre-windows-x86_64.exe`, `vanguard-fenetre-linux-x86_64`), their SHA-256 fingerprints
(`SHA256SUMS.txt`), and `derniere.txt`: the version, then the fingerprint and size of each program, signed with
Ed25519 (`derniere.txt.sig`) on the author's computer, as is the list of past versions (`historique.txt`). A program
only opens the window built with it: that window's fingerprint is written into the program. There is no macOS build. Vanguard only installs a program described by a manifest that
the author's key signed, and only a newer version: a change made here by anyone else is refused.

---

Ce dépôt ne contient que les programmes publiés de Vanguard, pour qu'il se mette à jour sans sa clé USB. Chaque
version a les deux programmes (Windows, Linux), leurs fenêtres facultatives, leurs empreintes SHA-256 et
`derniere.txt`, signé en Ed25519 sur l'ordinateur de l'auteur, comme la liste des versions passées
(`historique.txt`) ; un programme n'ouvre que la fenêtre compilée avec lui. Pas de version macOS. Code source :
[d9v3/vanguard](https://github.com/d9v3/vanguard). Vanguard n'installe qu'un programme décrit par un manifeste que
cette clé a signé, et jamais une version plus ancienne.
