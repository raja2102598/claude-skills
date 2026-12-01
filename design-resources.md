# Claude Code design resources

Resources in timestamp order from [Chase AI's video](https://www.youtube.com/watch?v=N-vO8lhdxS4). Open a new Claude Code session after installing a skill.

| Time | Resource | Use it for | Setup |
| --- | --- | --- | --- |
| [0:00](https://www.youtube.com/watch?v=N-vO8lhdxS4&t=0s) | [Impeccable](https://github.com/pbakaus/impeccable) | Critique, polish and refine an existing interface. | Bundled. Run `/impeccable`. See the [bundled version and setup notes](impeccable/UPSTREAM.md). |
| 0:00 | [Taste Skill](https://github.com/Leonxlnx/taste-skill#install) | Art direction for image-led sites, with real-browser checks. | In Claude Code, run `/plugin marketplace add Leonxlnx/taste-skill`, then `/plugin install taste-skill@taste-skill`. Browser scripts need Node 22+ and Chrome, Edge or Chromium. |
| 0:00 | [Hallmark](https://github.com/Nutlope/hallmark#install) | Build or review a site using an editorial template and a lint pass. | `npx skills add nutlope/hallmark -g --agent claude-code`. Needs Node 18+. Rendered checks also need Chrome and `puppeteer-core`. |
| [3:35](https://www.youtube.com/watch?v=N-vO8lhdxS4&t=215s) | [Awwwards and Jury](https://github.com/juliobsz/skills) | Build an original creative site with `/awwwards`, then score the rendered result with `/jury`. | Bundled as [awwwards](awwwards/SKILL.md) and [jury](jury/SKILL.md). Their browser tooling uses Node 20+, Playwright with Chromium, and axe-core. |
| [4:30](https://www.youtube.com/watch?v=N-vO8lhdxS4&t=270s) | [Site Clone](https://github.com/cth9191/site-clone#install) | Inspect layout and motion or rebuild pages you own or have permission to reproduce. | Follow the upstream copy instructions for all four folders: `clone-site`, `dom-clone`, `shader-extract`, and `remix-site`. The workflow needs browser tooling. |
| [5:14](https://www.youtube.com/watch?v=N-vO8lhdxS4&t=314s) | [React Bits](https://reactbits.dev/) | Add a specific animated React component, text effect, or background. | Start with the [existing component inventory](pick-ui-library/references/ui-reference-index.md#react-bits). Add the chosen variant via [the registry](https://reactbits.dev/get-started/installation) or use [shadcn MCP](https://reactbits.dev/get-started/mcp). |
| [5:59](https://www.youtube.com/watch?v=N-vO8lhdxS4&t=359s) | [Awesome DESIGN.md](https://github.com/VoltAgent/awesome-design-md) | Use typography, spacing, and color references to write a project's own `DESIGN.md`. | Browse [design-md/](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md) and select a relevant reference. |
| [6:58](https://www.youtube.com/watch?v=N-vO8lhdxS4&t=418s) | [Oil Motion](https://github.com/oil-oil/oil-motion/blob/main/README.en.md#installation) | Map video or frame sequences to scroll, pointer or other interactive input. | Bundled as [oil-motion](oil-motion/SKILL.md). Run `/oil-motion`. Local processing uses Python 3.10+, Pillow, FFmpeg and ffprobe. Optional media generation uses a provider API key. |
| [7:15](https://www.youtube.com/watch?v=N-vO8lhdxS4&t=435s) | [Animate](https://github.com/cth9191/animate#install) | Render short procedural Canvas animations and explainers as MP4s. | In Claude Code, run `/plugin marketplace add cth9191/animate`, then `/plugin install animate@animate`. Needs Node 18+, Playwright with Chromium, and FFmpeg. |
| [8:16](https://www.youtube.com/watch?v=N-vO8lhdxS4&t=496s) | [AnyMachine](https://github.com/apekshik/anymachine) | Study reusable Blender Python workflows for rigging and animating mechanical models. | Use the upstream examples with the Blender version listed for each model. |
| 8:16 | [Blender to Web](https://github.com/cth9191/blender-to-web#install-the-codex-skill) | Export editable Blender work to GLB and add browser interaction with Three.js. | Upstream documents Codex. For Claude Code, its installer supports `python3 scripts/install_skill.py --skills-dir ~/.claude/skills`. Claude Code execution has not been verified here. |
| [9:26](https://www.youtube.com/watch?v=N-vO8lhdxS4&t=566s) | [Blueprint](https://github.com/Nyxera0x/blueprint#install) | Turn a floor plan or sketch into an architectural render or walkthrough. | `npx skills add Nyxera0x/blueprint -g -a claude-code`. Needs Blender 4.2+, Python with Pillow, and FFmpeg. Plan-image reading also needs OpenCV and NumPy. |

For projects that already use shadcn, merge this React Bits registry entry into `components.json` under `registries`:

```json
{
  "registries": {
    "@react-bits": "https://reactbits.dev/r/{name}.json"
  }
}
```

Then install a working variant such as `npx shadcn@latest add @react-bits/SplitText-TS-TW`.
