<p align="center">
  <a href="https://thomasgorisse.github.io/">
    <img src="assets/banner.png" alt="Thomas Gorisse — Spatial 3D & AR · Multi-Agent Mobile SDKs · Creator of SceneView (Apache 2.0)" width="100%">
  </a>
</p>

<p align="center">
  <a href="https://thomasgorisse.github.io/"><img src="https://img.shields.io/badge/Website-thomasgorisse.github.io-0f172a?style=flat-square&logo=googlechrome&logoColor=93c5fd" alt="Website thomasgorisse.github.io"></a>
  <a href="https://github.com/sceneview/sceneview"><img src="https://img.shields.io/github/stars/sceneview/sceneview?style=flat-square&label=SceneView%20Stars&color=eab308&logo=github" alt="SceneView GitHub Stars"></a>
  <a href="https://www.linkedin.com/in/thomas-gorisse/"><img src="https://img.shields.io/badge/LinkedIn-thomas--gorisse-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://www.youtube.com/@thomasgorisse"><img src="https://img.shields.io/badge/YouTube-%40thomasgorisse-FF0000?style=flat-square&logo=youtube&logoColor=white" alt="YouTube"></a>
  <a href="https://x.com/thomas_gorisse"><img src="https://img.shields.io/badge/X-%40thomas__gorisse-111827?style=flat-square&logo=x&logoColor=white" alt="X"></a>
</p>

### Thomas Gorisse

**Mobile SDKs and the AI agent pipeline behind them · Creator of SceneView, open-source 3D & AR**\
Nantes, France · [thomasgorisse.github.io](https://thomasgorisse.github.io/)

I build cross-platform mobile SDKs and the multi-agent engineering pipelines behind them. Coding agents implement, run on-device verification, and execute independent code reviews across **Gemini / Antigravity**, **Cursor**, **GitHub Copilot**, **Codex**, and **Claude Code** — while I own the architecture, API contracts, and quality gates.

---

### Featured Live Showcases & Apps

<table>
  <tr>
    <td width="92" align="center">
      <a href="https://thomasgorisse.github.io/arcamera/dragon/">
        <img src="https://thomasgorisse.github.io/arcamera/dragon-poster.jpg" width="68" alt="Living AR Dragon showcase">
      </a>
    </td>
    <td>
      <strong><a href="https://thomasgorisse.github.io/arcamera/dragon/">Living AR Dragon × AI Showcase</a></strong><br>
      Real 1:1 ARCore + Filament floor anchor with ground shadows, brought to life directly in the room.<br>
      <a href="https://thomasgorisse.github.io/arcamera/dragon/">Watch Live Showcase</a> · <a href="https://github.com/sceneview/sceneview">Built with SceneView</a>
    </td>
  </tr>
  <tr>
    <td width="92" align="center">
      <a href="https://thomasgorisse.github.io/arcamera/">
        <img src="https://thomasgorisse.github.io/assets/apps/3d-ar-model-viewer.png" width="68" height="68" alt="3D AR Viewer icon">
      </a>
    </td>
    <td>
      <strong><a href="https://thomasgorisse.github.io/arcamera/">3D AR Viewer: AI Model Maker</a></strong> · <code>Android · iOS</code><br>
      Inspect <code>.glb</code>, <code>.gltf</code>, <code>.stl</code>, <code>.obj</code>, <code>.ply</code>, and <code>.3mf</code> models — or turn a photo into a 3D model — and place them in your room at true 1:1 scale.<br>
      <a href="https://thomasgorisse.github.io/arcamera/">Web Inspector</a> · <a href="https://play.google.com/store/apps/details?id=com.gorisse.thomas.arcamera">Google Play</a> · <a href="https://apps.apple.com/us/app/3d-ar-viewer-ai-model-maker/id6790808866">App Store</a>
    </td>
  </tr>
  <tr>
    <td width="92" align="center">
      <a href="https://thomasgorisse.github.io/willitfit/">
        <img src="https://thomasgorisse.github.io/assets/apps/will-it-fit.png" width="68" height="68" alt="Will It Fit icon">
      </a>
    </td>
    <td>
      <strong><a href="https://thomasgorisse.github.io/willitfit/">Will It Fit: Furniture in AR</a></strong> · <code>Android</code><br>
      Verify whether a sofa, wardrobe, desk, or appliance clears a doorway, 90° hallway turn, elevator, or car boot in real 3D and AR.<br>
      <a href="https://thomasgorisse.github.io/willitfit/">3D Web Calculator</a> · <a href="https://play.google.com/store/apps/details?id=com.gorisse.thomas.willitfit">Google Play</a>
    </td>
  </tr>
  <tr>
    <td width="92" align="center">
      <a href="https://sceneview.github.io/">
        <img src="https://thomasgorisse.github.io/assets/apps/sceneview-demo.png" width="68" height="68" alt="SceneView Demo icon">
      </a>
    </td>
    <td>
      <strong><a href="https://sceneview.github.io/">SceneView Demo: 3D &amp; AR SDK</a></strong> · <code>Android · iOS</code><br>
      Live 3D and augmented-reality showcase scenes on your phone, each linked directly to its open-source Compose implementation.<br>
      <a href="https://sceneview.github.io/">Docs &amp; Web Demo</a> · <a href="https://play.google.com/store/apps/details?id=io.github.sceneview.demo">Google Play</a> · <a href="https://apps.apple.com/us/app/sceneview-demo-3d-ar-sdk/id6761329763">App Store</a>
    </td>
  </tr>
</table>

---

### Open Source — SceneView

[**sceneview/sceneview**](https://github.com/sceneview/sceneview) is an **Apache 2.0** declarative 3D & AR SDK for **Jetpack Compose** (`Filament` + `ARCore`), **Web** (`Filament.js` + `WebXR`), and **Compose Multiplatform**.

- **Adoption**: **More than 1,300 stars on GitHub**, and **over 500 public repositories declare it as a dependency** — shipped in production apps including Volkswagen, Audi, Porsche, CUPRA, Philips Hue, IKEA, Medal, Bitkey, Meshtastic, and Wikiloc.
- **AI-ready developer experience**: Tool-agnostic by design, shipping a standard MCP server (`npx -y sceneview-mcp`), [`AGENTS.md`](https://github.com/sceneview/sceneview/blob/main/AGENTS.md), and [`llms.txt`](https://sceneview.github.io/llms.txt) so any coding assistant (Gemini / Antigravity, Cursor, GitHub Copilot, Codex, Claude Code) generates valid SceneView code on the first try.

#### Upstream & Foundation Contributions

- [**Sceneform Maintained**](https://github.com/sceneview/sceneform-android) — kept Google's archived Sceneform alive on Filament and modern ARCore; evolved into SceneView (now archived).
- [**Google Filament**](https://github.com/google/filament/pulls?q=is%3Apr+is%3Amerged+author%3AThomasGorisse) — merged fixes and JNI APIs upstream in Google's real-time PBR renderer.
- [**kotlin-math**](https://github.com/romainguy/kotlin-math/pulls?q=is%3Apr+is%3Amerged+author%3AThomasGorisse) — merged quaternion, interpolation, and graphics math utilities used across SceneView.
