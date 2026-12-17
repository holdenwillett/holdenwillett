# Holden Willett

I build software, from browser apps and multiplayer networking to build pipelines that reverse-engineer game file formats.

## Featured projects

### 🚗 GTA San Andreas DE car conversion pipeline (private)
A build pipeline that converts 3D car models into working vehicles for *GTA San Andreas: The Definitive Edition* (Unreal Engine 4).

* Reverse-engineered undocumented binary asset formats to find why stock Unreal output crashed the game, then wrote patchers to fix them
* Automated a Blender → Unreal Engine 4.26 → custom-patcher → packaging pipeline, driven by per-car config files
* Hardened an archive extractor against path traversal and decompression bombs, with a 23-case test suite

Python · Bash · Blender API · Unreal Engine 4 · binary file formats

### 🎯 Bankshot · multiplayer networking
A multiplayer browser game, built for a communication networks course, that makes network delay visible and measurable.

* Built a Go server that can delay one player's updates by 0, 100, or 200 milliseconds
* Each browser records when it draws a numbered bounce, so the delay shows during play and can be measured afterward
* Documented the game's network protocol

Go · WebSockets &nbsp; [Explore Bankshot](https://github.com/holdenwillett/BankShotProject-CommunicationNetworks) · [Read the network protocol](https://github.com/holdenwillett/BankShotProject-CommunicationNetworks/blob/HEAD/docs/PROTOCOL.md)

### 🧦 Sock Drawer · AI wardrobe assistant
A mobile-friendly way to plan an outfit from clothes you already own, built as a team for a Generative AI Tools course.

* Start from a sample wardrobe or add your own clothing photos
* Combine pieces and preview a virtual try-on
* Listen to a spoken description of the look

JavaScript · Node.js &nbsp; [Explore Sock Drawer](https://github.com/holdenwillett/SockDrawer-GAIT-Project)

### 🎬 MediaVault · personal media library
One place to keep track of movies, TV shows, games, and comics.

* Deployed web app, the quickest way to explore the library

TypeScript · Next.js &nbsp; [Open MediaVault](https://mediavault-tracker.vercel.app/) · [Browse the code](https://github.com/holdenwillett/mediavault)
