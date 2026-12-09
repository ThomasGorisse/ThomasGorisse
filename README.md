<a href="https://thomasgorisse.github.io/">
  <img src="assets/banner.png" alt="Thomas Gorisse. Mobile SDKs and the AI agent pipeline behind them · Creator of SceneView, open-source 3D & AR. A sideboard, a camera and a plant: one still life for four tools, Render, Create, Measure and Sell." width="100%">
</a>

**Mobile SDKs and the AI agent pipeline behind them · Creator of SceneView, open-source 3D & AR**<br>
Nantes, France · [thomasgorisse.github.io](https://thomasgorisse.github.io/) · [LinkedIn](https://www.linkedin.com/in/thomas-gorisse/) · [YouTube](https://www.youtube.com/@thomasgorisse) · [X](https://x.com/thomas_gorisse)

I build SceneView, an open-source 3D and AR SDK for Android, and a few tools around it. Coding agents do much of the implementing, the on-device checks and the code review. I own the architecture, the API and the bar a change has to clear.

### One scene, four tools

On my site, the four tools share one still life: a sideboard, a camera and a plant. Each one does something different with it.

<table>
  <tr>
    <td width="72" align="center"><a href="https://thomasgorisse.github.io/#sceneview"><img src="https://thomasgorisse.github.io/assets/hub-2026-media/icons/sceneview.png" width="48" height="48" alt="SceneView"></a></td>
    <td><strong><a href="https://github.com/sceneview/sceneview">SceneView</a></strong> · <em>Render</em><br>
      Filament rendering and ARCore placement, written as plain Jetpack Compose code. Apache 2.0.<br>
      <a href="https://sceneview.github.io/">Docs</a> · <a href="https://github.com/sceneview/sceneview">Source</a> · Demo app on <a href="https://play.google.com/store/apps/details?id=io.github.sceneview.demo">Google Play</a> and <a href="https://sceneview.dev/web-demo/">in the browser</a></td>
  </tr>
  <tr>
    <td width="72" align="center"><a href="https://thomasgorisse.github.io/#armv"><img src="https://thomasgorisse.github.io/assets/hub-2026-media/icons/armv.png" width="48" height="48" alt="3D AR Viewer"></a></td>
    <td><strong><a href="https://thomasgorisse.github.io/#armv">3D AR Viewer</a></strong> · <em>Create</em><br>
      Turn a photo into a 3D model, or open a GLB, STL, OBJ or PLY file, then place it in the room at real size.<br>
      <a href="https://play.google.com/store/apps/details?id=com.gorisse.thomas.arcamera">Google Play</a> · <a href="https://apps.apple.com/app/id6790808866">App Store</a> · <a href="https://thomasgorisse.github.io/arcamera/">Real-size inspector in the browser</a></td>
  </tr>
  <tr>
    <td width="72" align="center"><a href="https://thomasgorisse.github.io/#willitfit"><img src="https://thomasgorisse.github.io/assets/hub-2026-media/icons/willitfit.png" width="48" height="48" alt="Will It Fit"></a></td>
    <td><strong><a href="https://github.com/ThomasGorisse/will-it-fit">Will It Fit</a></strong> · <em>Measure</em><br>
      Check that a sofa, a wardrobe or a fridge goes through the door, round the hallway or into the car boot before you carry it.<br>
      <a href="https://play.google.com/store/apps/details?id=com.gorisse.thomas.willitfit">Google Play</a> · <a href="https://apps.apple.com/app/id6843017159">App Store</a> · <a href="https://thomasgorisse.github.io/willitfit/">Fit checker in the browser</a></td>
  </tr>
  <tr>
    <td width="72" align="center"><a href="https://thomasgorisse.github.io/#shopify"><img src="https://thomasgorisse.github.io/assets/hub-2026-media/icons/shopify3d.svg" width="48" height="48" alt="Shopify 3D"></a></td>
    <td><strong><a href="https://sceneview.github.io/shopify/">Shopify 3D</a></strong> · <em>Sell</em><br>
      Product pages in 3D and AR from one product photo, with AR that also works on Android.<br>
      <a href="https://sceneview.github.io/shopify/">How it works</a></td>
  </tr>
</table>

### Open source

[**sceneview/sceneview**](https://github.com/sceneview/sceneview) is declarative 3D and AR for Jetpack Compose (Filament and ARCore), the web (Filament.js and WebXR) and Compose Multiplatform. It has more than 1,300 stars on GitHub, and over 500 public repositories declare it as a dependency.

It is written to be used by coding agents as much as by people: an MCP server (`npx -y sceneview-mcp`), an [`AGENTS.md`](https://github.com/sceneview/sceneview/blob/main/AGENTS.md) and an [`llms.txt`](https://sceneview.github.io/llms.txt), so Gemini, Cursor, Copilot, Codex or Claude Code have the current API in front of them instead of guessing it.

Upstream work it stands on:

- [**Sceneform Maintained**](https://github.com/sceneview/sceneform-android) kept Google's archived Sceneform running on Filament and current ARCore, and grew into SceneView. It now gets maintenance releases only: 1.24.0 (November 2026) adds 16 KB page sizes.
- [**Google Filament**](https://github.com/google/filament/pulls?q=is%3Apr+is%3Amerged+author%3AThomasGorisse): merged fixes and JNI APIs in Google's real-time PBR renderer.
- [**kotlin-math**](https://github.com/romainguy/kotlin-math/pulls?q=is%3Apr+is%3Amerged+author%3AThomasGorisse): merged quaternion, interpolation and graphics math used across SceneView.
