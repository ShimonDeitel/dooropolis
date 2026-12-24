---
name: walk-through-a-floor-plan
description: Turn a floor plan, a sketch or a wish into a 3D building the person can walk through, with Dooropolis. Use when somebody shares a floor plan or a drawing of a home or a block, wants to see it in 3D, or asks you to design a layout they can walk through.
---

# Walk through a floor plan

1. **Read the drawing.** First the outline, then every room with its size, then doors and windows. Use the sizes written on it. If there are none, take a normal door as 0.85 m and measure from that, and say so.
2. **Write the rooms down.** The top left corner of the building is x = 0, y = 0. x goes right, y goes down the paper. Measure to the middle of the walls, so that neighbouring rooms share an edge exactly, without gaps or overlaps.
3. **Doors and windows.** Every room needs a way in. The front door goes to "outside", with kind "front". Place each one with "near", the point [x, y] on the wall where its middle sits; that also works on slanted walls. A room that is not a rectangle gets its corners.
4. **More than one floor?** Put a room of kind "stairs", about 2.6 x 4.5 m or larger, in the same place on every floor, with its door at the same end. Use "repeat" for floors that are the same.
5. **The outside** is not on a floor plan. Take it from elevations, photos or the person. If nobody knows, leave it out.
6. **Call `build_from_plan`** with all floors at once. If `to_fix` is not empty, repair those points and call it again with the whole plan.
7. **Tell the person** in a few words what you guessed, and give them the link.

To change something later, call `get_building` with the id, change the plan, and build it again. Delete a building only when the person asks for it.
