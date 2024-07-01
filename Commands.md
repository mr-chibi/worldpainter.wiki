### How do I get access to commands?
- **/team join mc_painters [player]** - Limited Worldpainter Permissions for basic painter tools.
- **/team join mc_worldpainter [player]** - Full Access to Worldpainter Permissions for Advanced tools.

### Mr_Chibi's Full Access Worldpainter
*It's Similar to **Worldedit**, but this is my version works differently less typing more automation!*
- Commands from limited worldpainter can be access through Full access worldpainter.

### New Brush Types:
- **Pos Brush** - Used for setting positions 1 & 2, when right clicking and when right clicked a "3rd" time it will reset.

### New Commands:
- **/trigger paint_tools** - Adds bonus brush called, "Pos Brush".
- **/trigger paint_set** - player holding block in their "**mainhand**" and toggling command will set blocks from POS1 & POS2.
- **/trigger paint_replace** - player holding block in their "**offhand**" will be "**REPLACE BLOCK**" & "**mainhand**" will set it as new block in it's place.
- **/trigger paint_hollow** - player holding block in their "**mainhand**" it will create a cube, but inside will be hollow.
- **/trigger paint_paste** - Gets coords from "**position 1**" & "**position 2**" and where ever player stands it will paste from XYZ corner.

***

### Mr_Chibi's Limited World Painter [Basic Commands]:
- **/trigger paint_tools** - grants player variety of tools for painting.
- **/trigger paint_sel** - resets all tools & selections.

### Mr_Chibi's World Painter [3D Commands]:
**NOTE**: If you like these to speed up you can also do following command:<br>
***/tick rate [amount]***, but when you're done using it you set it back to vanilla's rate of ***/tick rate 20***

*These commands have a minimum value of "2" and max value of "23".*<br>

- **/trigger paint_cube set [amount]** - Creates a 3D cube with insides filled.
- **/trigger paint_fill set [amount]** - Creates a filled in square.
- **/trigger paint_hollow set [amount]** - Creates a cube with a hollow inside.
- **/trigger paint_outline set [amount]** - Creates a square outline.
- **/trigger paint_walls set [amount]** - Creates a wall outline.

### How do I uninstall?
- /function #mc_worldpainter:uninstall
- /datapack disable "[pack name]"
