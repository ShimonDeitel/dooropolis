# Dooropolis

Give your assistant a floor plan, a sketch or a wish. Dooropolis stands the building up in 3D and you walk through it, floor by floor.

![The red door](assets/logo.png)

![A block of flats that stood up out of its floor plan](assets/block.png)

Try one without installing anything: https://dooropolis.eloai.io/b/corner-block

## Add it

| Assistant | How |
|---|---|
| Claude, ChatGPT and others | Add a custom connector with the address `https://dooropolis.eloai.io/mcp`, without sign-in |
| Claude Code | `/plugin install dooropolis --marketplace ShimonDeitel/dooropolis` |
| Claude Code, only the server | `claude mcp add --transport http dooropolis https://dooropolis.eloai.io/mcp` |
| Gemini CLI | `gemini extensions install https://github.com/ShimonDeitel/dooropolis` |

Then say: *Here is my floor plan. Stand it up with Dooropolis, I want to walk through it.*

## Tools

| Tool | What it does |
|---|---|
| `build_from_plan` | Stands a building up from its rooms, doors and windows, shows it in the chat and returns its link |
| `check_plan` | Says what does not fit, without keeping anything |
| `get_building` | Shows a building again and returns its plan, to change it |
| `delete_building` | Deletes a building, with the key it came with |

The files here only connect an assistant to the server at `https://dooropolis.eloai.io/mcp`; nothing runs on your computer. There is no AI in the server. The assistant reads the drawing; Dooropolis does the geometry, so the same plan always gives the same building.

The files here are under the MIT license. The name Dooropolis and the red door icon are not.

[Privacy](https://dooropolis.eloai.io/privacy) · [Terms](https://dooropolis.eloai.io/terms) · [Help](https://dooropolis.eloai.io/help)
