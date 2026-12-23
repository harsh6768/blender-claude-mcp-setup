# Blender + Claude MCP setup

Control Blender from Claude Desktop with plain-language prompts, using the official **Blender Lab** MCP plugin.

Build a 3D scene in Blender by prompting Claude, then use it as a camera and motion reference for an AI video in Google Flow.

## How it works

The setup has two parts, and you need both:

| Part | What it is | What it does |
| --- | --- | --- |
| Claude side | The **Blender** plugin in Claude Desktop (by Blender Lab) | Gives Claude its Blender tools |
| Blender side | The **MCP** add-on in Blender (by Blender Lab) | Runs a local server on `localhost:9876` that Claude talks to |

```
Claude Desktop  ──(Blender plugin)──▶  localhost:9876  ──▶  Blender MCP add-on  ──▶  your scene
```

## Requirements

- Claude Desktop (macOS or Windows)
- Blender **5.1 or newer**, as the Blender Lab page requires (tested on Blender 5.3, free from [blender.org](https://www.blender.org/download/))

## Step 1: Install the Blender plugin in Claude Desktop

1. In Claude Desktop, open **Plugins** in the sidebar and search for **Blender** (by Blender Lab, verified).
2. Click **Install**. The page should show "All requirements met".

![Blender plugin in Claude Desktop](screenshots/01-claude-desktop-blender-plugin.png)

> You don't need to edit `claude_desktop_config.json` or install `uv`. Those steps are for the community "MCP for Blender" project, which isn't used here.

## Step 2: Install the MCP add-on in Blender and start the server

The plugin alone isn't enough. Until this step, Claude reports `Cannot connect to Blender at localhost:9876`.

1. Open [blender.org/lab/mcp-server](https://www.blender.org/lab/mcp-server/) in a browser, with Blender open next to it.
2. Drag the page's install link onto the Blender window, and allow Blender to add the **lab** extension repository.
3. Drag the same link in a second time. This installs the add-on. (Or use the page's **download** link and Blender's **Install from Disk**.)

![Blender Lab MCP Server page with the Drag and Drop into Blender button](screenshots/02-blender-lab-addon-page.png)

4. In Blender, open **Edit → Preferences → Add-ons**, find **MCP** (Blender Lab, v1.0.3), and tick it on.
5. Click **Start MCP Server**. The panel then shows **Server is running** on `localhost`, port `9876`.
6. Leave **Auto Start** ticked, so the server starts every time Blender opens.

![Blender MCP add-on running](screenshots/03-blender-mcp-addon-running.png)

Source: [Using the Blender connector in Claude](https://claude.com/resources/tutorials/using-the-blender-connector-in-claude)

## Step 3: Test it

With Blender open, ask Claude something like:

> Build a scene with a ground plane, two rows of pillars with glowing lamps, and a simple character that walks forward over 120 frames. Add a camera that dollies in while tracking the character's head.

Claude built this demo scene in the `Demo_Scene` collection. The default cube was hidden, not deleted.

- A dark ground with two rows of pillars topped with glowing blue lamps
- A simple orange character walking forward from frame 1 to frame 120
- A camera dollying in on a 35 mm lens while tracking the character's head
- A warm sun light and a dark blue sky

Press **Spacebar** in Blender to play it.

![Demo scene camera view](screenshots/04-demo-scene-camera-view.png)

## Next: Turn the scene into an AI video with Google Flow

1. Ask Claude to build the scene, place the characters, and animate the camera.
2. Render key frames, or a short low-quality clip, of the camera move.
3. Upload the renders to Google Flow as start/end frames or references, and write a prompt for the final look.

## Tips

- Save your `.blend` file before asking Claude for big changes. Claude can run any Python inside Blender.
- Keep Blender open while you use Claude.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `Cannot connect to Blender at localhost:9876` | Open Blender and check that Preferences → Add-ons → MCP shows "Server is running" |
| Server is running but Claude still can't connect | Check that the host is `localhost` and the port is `9876`, then restart Claude Desktop (Cmd+Q) |
| No "MCP" add-on in Blender | Do both drags from Step 2. The first drag only adds the lab repository |
