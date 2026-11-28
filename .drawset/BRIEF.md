Drawset brief, effectcraft (built 00:54, 80c5526). A free, open-source compositor for motion graphics, like After Effects in Rust.
Stack: GitHub Actions, Cargo.
Parts: desktop, engine, render, project, export, effects, media, gpu, cli, mcp, script, web. Main flows: an agent edits a composition, render a composition to a video file.
Open question Q-1: why does File > Export > Adobe Premiere Pro Project... write a Final Cut Pro XML file? (8 more open)
Inferred, not confirmed yet: D-24, D-23, D-22, D-21, D-20, D-19, D-18, D-17, ….
Recent decisions: D-24 Premiere Pro interop goes through the public ti…, D-23 Scripts edit the project only through engine co…, D-22 The engine knows nothing about the interface.
Record decisions with `drawset note` when you finish a task.
