<p align="center"><img src="assets/banner.svg" width="100%" alt="MeMe: Make a meme from any photo and share it"></p>

Pick a photo from your library or take one with the camera, type a caption on top and bottom in classic meme lettering, and share the finished image anywhere through the share sheet.

```mermaid
flowchart LR
    P["Pick or take<br/>a photo"] --> T["Type top and<br/>bottom text"] --> G["Render the<br/>meme image"] --> S(["Share sheet"])
```

Small details that make it feel right: the keyboard pushes the view up only when editing the bottom caption, the text has a white fill with a black outline, and the toolbars are hidden while the image is rendered.

| File | What it does |
|---|---|
| [`MemeEditorViewController.swift`](MeMe-iOS-master/MeMe/MemeEditorViewController.swift) | Image picker, text fields, keyboard handling, rendering and sharing |
| [`Meme.swift`](MeMe-iOS-master/MeMe/Meme.swift) | The meme model |
| [`meme_v2.pdf`](meme_v2.pdf) | Project specification |

Open `MeMe-iOS-master/MeMe.xcodeproj` in Xcode and run. Built for the Udacity iOS Developer course.

---

<sub>By <a href="https://github.com/sharathsrini">Sharath Srinivasan</a> · more work at <a href="https://sharathsrini.github.io">sharathsrini.github.io</a></sub>
