# Groom Brush — User Guide (v0.4.0)

🇺🇸 English | [🇰🇷 한국어](./KO_index.md)

Groom Brush lets you comb, smooth, cut, clump, lift, curl and otherwise reshape the hair curves of a Groom asset **directly in the Unreal Engine level editor viewport**, with brushes, the way the hair brushes work in Blender. It also gives you a selection mask, symmetry, groom-wide actions (clumping, clump IDs, guides), hair painting, per-group simulation settings, hair cards and tube hair LODs, combining grooms and a physically based hair material with colour presets.

<a href="assets/viewport.jpg"><img src="assets/viewport.jpg" alt="Groom Brush in the Unreal Engine 5.9 viewport"></a>

*Unreal Engine 5.9 editor captures. The pictures in this guide are composed from real captures of the plugin; the captions in the pictures were added afterwards.*

Groom Brush is sold on Fab by [Chamiseul Studio Ci](https://www.fab.com/sellers/Chamiseul%20Studio%20Ci). This guide is also included in the plugin as `Docs/GroomBrush_Guide.md`.

## Release notes

### 0.4.0 (Unreal Engine 5.9, 5.8, 5.7 and 5.6)

* **Ask an AI assistant to style the hair** (Unreal Engine 5.8 and later): "make the hair at the back clumpier", "comb it back", "a bit more volume on top". The Unreal Assistant and MCP clients (Claude Code and others) get Groom Brush tools; one request is one Ctrl+Z step (see *AI assistants*).
* **Distance LODs for hair cards**: *Card LODs* 2 or 3 also builds lighter cards for further away (see *Hair cards*).
* Fixed: **Show the cards / tubes in the viewport would not stay ticked on a MetaHuman** (its LOD Sync component took the LOD back every frame).
* Fixed: on MetaHuman hair the **back of the head disappeared at the card or tube LOD** (the groom hides one hair group in its far LODs). Removing the cards also brings the groom's far meshes back.
* Fixed: **cards and tubes of MetaHuman hair came out darker than the strands**. They now read the MetaHuman material's melanin, redness, dye and grey amount, and their shading is lighter (*Color Depth* 1.0, *Self Shadow* 0.3).
* Improved: **hair cards follow parted hair better** (solid tabs on the forehead are gone): a clump whose strands go two ways gets its own cards, card ends narrow, and card points under the skin are lifted above it. Parted hair needs more cards for this (MetaHuman MediumWavyBob: 2204 to 2999 cards, 110k to 137k triangles). Press *Build cards* again for cards made before.
* Fixed: **blonde, light and white hair cards and tubes came out darker than the strands**. The lighter the natural hair colour, the more the material lifts their colour and scattered light. Dyed and painted colours are not changed; dyed hair can still look different on cards than on strands.
* Fixed: **dark hair cards and tubes showed a grey sheen** against light from behind. The material now lets through less of that light the darker the hair is; light hair looks as before.
* Improved: **hair cards show strand lines** instead of smooth ribbons. The material draws them along each card at a size that follows the distance, and they fade out when a card is only a few pixels wide. The setting *Strand Detail* (1 on cards built here; 0 switches it off) is in the card material instance. Press *Build cards* again for cards made before.
* **Braids**: the Hair Tie tool also plaits. **Braid** and **Twin braids** buttons make a three-bundle braid at the back or on both sides, and *Plait into a braid* turns any tie into a braid. The weave is a real plait (every strand passes in front of the middle one, then behind it), with a *flat twist* and a *rope* as other styles, and sliders for width, crossings, depth, roundness, bumps, end size, turn, loose tip and stray hairs (see *Hair tie*).
* **Pen pressure**: a drawing tablet or pen display changes the brush with its pressure (*Pen pressure* in the Brush section: strength or size, and how light the lightest touch is). It uses Unreal's *Stylus Input* plugin, which Groom Brush turns on by itself. The mouse is not affected.
* **Hair of another head** (a hairstyle made for another head, for example a MetaHuman sample style on your character) is edited where it is drawn: the brush no longer works below the hair.
* **Quick strokes share one rebuild**: after a stroke the wait grows with the time a rebuild takes (*Wait longer when a rebuild is slow*), the screen tells how many strokes wait, and **Enter** shows them at once.
* New **Hair Tie** tool (Shift+4): one button makes a **low or high ponytail, twin tails, a half-up or a bun**, or click the hair to tie it there. **Tie strength**, bundle size, volume, hang, fan and waves; a band on the head (rubber band, hair elastic or scrunchie, any colour); drag the band to move it; **Open** and **Tie again** whenever you like (see *Hair tie*).
* **A tie holds in the hair simulation**: in play the tied hair stays in its band and the hair below it still swings (*Keep the tie in simulation*, on by default). Playing or simulating keeps the ties and the undo steps.
* New groom action **Guides to Strands**: makes strands out of the guides, the opposite of the Guide tool.
* Three new brushes: **Grab** (take hold of the hair and drag it; dragging back puts it back; works with Symmetry), **Twist** (swirl the hair around the brush centre) and **Part** (drag a parting). Keys Shift+1, 2, 3; all three also in the scripting library.
* **The right mouse button only moves the view.** It no longer smooths the hair (use Shift + left button), and a right click while a groom is edited no longer changes the selection. With the right or middle button down, the left button moves the view too.
* **Fast strokes are filled in**: the brush steps along the hair surface between two mouse positions, and the last movement before the button goes up is applied.
* **Cut is exact**: whole segments are tested (a small brush between two control points cuts), and with *Projected falloff* or on guides the cut sits on the rim of the brush circle instead of in the middle of a segment.
* **Smooth** keeps the hair length (new option *Keep hair length*, on).
* **Length** extends or trims the tips, so curls and waves keep their size (new default; *Scale the whole hair* works as before).
* Fixed: on a scaled groom component Comb and Slide moved the hair by the wrong distance.
* Clump to the nearest guide runs on all CPU cores.
* A narrow panel no longer draws the hair group label under the *Sim* box.

### 0.3.0 (Unreal Engine 5.8)

* **English / Korean**: a button at the top of the panel switches the language of the panel and of the viewport text.
* New **Combine grooms (Beta)**: builds one groom asset from the target groom and any number of other grooms (hair, eyebrows, eyelashes, moustache, beard, a bun, a fringe), picked from the grooms of your project folders (searched automatically), the MetaHuman sample grooms of the engine or the Content Browser. Grooms made for another head are fitted to the head of the target (with a fit check of the roots against the skin), every added groom shows in the viewport first, and the result gets its own binding, can be assigned to the target at once, and works with hair cards and tubes. Also: one-click face sets, group rename and reorder, part presets (no simulation for brows, lashes, fuzz; a hair colour for the added parts), recipes (save and load a combination) and a fit check of every hair group against the skin.
* New **Hair cards (Beta)**: every clump of the ticked hair groups becomes a card (a flat strip), the strands of the clump are drawn into a texture atlas (coverage, hair parameters, colour), and the strips are added to the groom as an extra LOD (Unreal's Cards geometry) with their own hair material. Cards per group, rings, width, strands per card, strand thickness, texture size, the screen size of the switch, painted strand colours in the atlas, a card colour, remove and rebuild, and a viewport preview of the card LOD. Everything runs inside the editor. The atlas has coverage, depth, tangent, hair parameters and colour planes, and **Make textures for existing cards** draws such an atlas for cards the groom already has (experimental).
* **Hair cards made like Unreal's (the MetaHuman card LODs as the reference):** tiles drawn the way Unreal's card generator draws them (neat strands, dense to sparse tiles, flyaways), the compact texture layout on a 4096 atlas (2048 for small groups), cards that lie in the layer of the hair and do not fan out, rings by length and curvature, up to 1200 cards per group. New console command `GroomBrush.ForceLOD <lod> [component]` to compare LODs in the viewport.
* **Hair cards: texture tiles and layers.** The cards of a group share large strand textures drawn from typical clumps (**Texture tiles**, much finer strands), longer hair gets an inner layer of cards that hides the scalp (**Layers**), and the hairline is uneven and soft.
* **Hair cards and tube hair get a real hair material and better textures:** the new `M_GroomBrush_HairCards` uses the melanin hair model of the strands material on the atlas (root to tip, a shade per strand, highlights, dye), a dithered coverage mask, a depth offset, **Color Depth** and **Self Shadow**; cards and tubes follow the strands' colour (also when a preset or slider changes). The atlas strands are finer, taper and fade at both ends, lean their own way and fill the whole card; dense groups get more cards, clumps of hair growing out of the skin get crossed cards. Tubes get a shared strand texture (strands, gaps, broken up tips). *Use the painted colours* is off by default for cards and tubes.
* New **Tube hair (Beta)**: every clump of the ticked hair groups becomes a tube; the tubes are saved as static meshes and added to the groom as an extra LOD (Unreal's Meshes geometry) for hair seen from far away. Tubes per group, corners, rings, thickness, tip size, the screen size of the switch, painted strand colours carried into the tubes, a tube colour, remove and rebuild, and a viewport preview of the tube LOD.
* New **Paint (Beta)** tool: paint the colour and the roughness of the strands into the groom (root to tip gradient, eyedropper on key I, fill and clear). The values are stored with the groom asset. The Groom Brush hair material can show them (*Use Groom Color*, new *Use Groom Roughness*).
* New **Simulation** section: the hair physics of each hair group (gravity, wind, air drag, stiffness and damping, thickness, density, sub steps, iterations), starting points (Stiff, Soft, Ponytail, Loose curls), **a root to tip gradient of the simulation strength** (root strength, tip strength, curve), copy to the other groups, with Undo.
* The hair group list no longer runs over the Zone buttons.

### 0.2.1

* **Unreal Engine 5.6, 5.7 and 5.8**: one source package per engine version, the same plugin and the same results on each. Brush calculations run at the same speed on all of them; the engine rebuild after a stroke is about twice as fast on 5.8 as on 5.6 and 5.7 for grooms with cards.
* **Panel in work order**: Target, Tool, Brush (with its four presets), Tool options, Curves, Symmetry and Hair groups come first, the sections you use now and then (Selection mask, Groom actions, Hair material, Update, Display, Shortcuts) follow. Every section folds by clicking its header, the state is kept while the editor runs. Picking the Mask tool opens the Selection mask, picking Zone opens the Hair groups. The bar at the bottom starts with Undo Stroke and Redo; Bake to Asset is the wide blue button at its end.
* New hair material preset **Caramel Brown**: soft, silky light brown with a rosy warmth, a few sun streaks and honey ends.
* Undo and Redo: on 5.6 and 5.7 going back to a state you have been in is restored from the cache at once.
* On 5.6 the groom asset keeps one description (Unreal's own editing API does too): the curves are in the asset from every stroke on, so Bake to Asset has nothing left to do and Reload reads the current curves. Duplicate the asset first, as always.

### 0.2.0

* New **Zone (Beta)** tool: moves hair into its own hair group so that the group can have its own simulation. Per-group *Sim* switch, *Into* / *Back* / *Merge*, full Undo (see *Simulation zones*).
* Viewport hotkeys: hold **B**, **N** or **M** and move the mouse to change radius, strength or falloff; **-** **=**, **;** **'**, **,** **.** step strength, falloff and tip weight.
* The selection mask is drawn in red, so it no longer looks like the editor's yellow selection.
* Faster rebuilds: the groom is rebuilt once per commit (a bake rebuilt it twice, a groom with several clump IDs per strand once more).
* Bound grooms (MetaHuman hair): Slide no longer rebuilds the binding after every stroke, and Thin, Add and Zone rebuild it in the background. The editor no longer stands still for seconds after these tools.
* Undo and Redo are quicker on grooms with cards, and a state you return to a second time is restored from the cache.
* The first stroke no longer pauses: the curve boxes and the scalp collision grid are built when the groom is loaded.

### 0.1.0

First release.

## 1. Requirements

| | |
|---|---|
| Engine | Unreal Engine **5.9** (also 5.8, 5.7 and 5.6; one download per engine version) |
| Platform | Windows 64-bit, editor only (nothing is added to packaged games) |
| Required plugin | **Groom** (plugin name `HairStrands`). It is enabled automatically together with Groom Brush. |
| Content | A Groom Asset (strand based hair) used by a Groom Component in your level, for example MetaHuman hair or your own grooms. |

A groom does not need a binding. If the groom has a Groom Binding, Groom Brush uses the binding's skin mesh as the scalp. Otherwise it looks for the skeletal mesh the groom hangs on or overlaps in the level, and as a last resort it uses the surface the hair roots make.

## 2. Install

1. Install the plugin to your engine from the Epic Games launcher / Fab, or copy the `GroomBrush` folder into the `Plugins` folder of your project.
2. Open the project. If Unreal asks to rebuild the module, choose **Yes**.
3. Check that **Edit > Plugins > Hair > Groom Brush** is enabled and restart the editor if asked.

## 3. Quick start

<a href="assets/quickstart.jpg"><img src="assets/quickstart.jpg" alt="The six steps in the editor, numbered"></a>

**First time? Follow the numbers in the picture.**

1. **Click your character** in the level. Any actor with a Groom Component works, for example a MetaHuman.
2. Press the **Groom Brush** button (the pencil next to the Play buttons), or open **Window > Groom Brush**. The panel opens.
3. Press **Activate Mode**. The top of the panel now says *MODE ACTIVE*.
4. **Pick a tool.** Start with **1 Comb**.
5. Move the mouse over the hair: a circle (the brush) appears. **Hold the left button and drag.** The curves you are changing are drawn as lines. The right mouse button only moves the view.
6. Happy with it? Press **Bake to Asset**, then save the groom asset in the Content Browser.

| I want to | Do this |
|---|---|
| Undo | **Ctrl + Z**, or **Undo Stroke** at the bottom of the panel |
| Make the brush bigger or smaller | **[** and **]** |
| Make it stronger or softer | **-** and **=** |
| Edit the beard or eyebrows instead of the hair | The **<** and **>** buttons under *Target* |

!!! warning "Make a backup"
    Groom Brush edits the groom asset itself, not a copy. Duplicate the groom asset (or keep your project under version control) before you start. **Undo Stroke** restores the curves from before the last stroke while the mode is active.

**Language:** the button at the top right of the panel switches the panel and the viewport text between English (default) and Korean (한국어). The choice is remembered.

<a href="assets/panel.jpg"><img src="assets/panel.jpg" alt="The Groom Brush panel"></a>

### The panel from top to bottom

The panel follows the order of the work. Click the header of a section to fold or unfold it; the state is kept while the editor runs.

| Section | Used for |
|---|---|
| **Target** | The groom that is edited, **Activate Mode**, the **<** **>** buttons, **Reload Asset** |
| **Tool** | The tools (keys 1-9, 0 and Shift+1 to 4) |
| **Brush** | Four starting points (Soft, Sharp, Tips Only, Reset), radius, strength, falloff, tip weight, front side, scalp collision |
| **Tool options** | The options of the tool you picked |
| **Curves** | Guides, strands, strands follow guides, projected falloff |
| **Symmetry** | Mirror every stroke |
| **Hair groups** | Which hair groups are edited; the Zone controls (opens when you pick Zone) |
| **Simulation** | The hair physics of each hair group: gravity, wind, stiffness, presets (opens when you pick Zone) |
| **Hair cards (Beta)** | Makes hair cards (flat strips with a texture atlas drawn from the strands) for the hair groups and uses them as a light LOD, all inside the editor |
| **Tube hair (Beta)** | Turns the clumps of the hair groups into tubes and uses them as a very light LOD for hair seen from far away |
| **Combine grooms (Beta)** | Builds one groom asset from the target groom and other grooms (hair, eyebrows, eyelashes, moustache, beard, a bun, a fringe), so that several hairs live in one groom asset |
| **Selection mask** | Opens when you pick the Mask tool |
| **Groom actions**, **Hair material**, **Update**, **Display**, **Shortcuts** | Folded until you need them |
| Bar at the bottom | The status line, **Undo Stroke**, **Redo**, **Rebuild Groom** and the blue **Bake to Asset** |

## 4. Mouse and keyboard

| Input | Action |
|---|---|
| Left mouse button | Paint with the selected tool |
| Shift + left mouse button | Smooth (with any tool) |
| Ctrl + left mouse button | Invert the tool (spread, push, shrink, remove guides, erase mask ...) |
| **1 ... 9**, **0** | Comb, Smooth, Cut, Clump, Lift, Length, Straighten, Frizz, Thin, Mask |
| **Shift + 1, 2, 3, 4** | Grab, Twist, Part, Hair Tie |
| Ctrl + click on a hair band (Hair Tie) | Open the tie, or tie it again |
| **[** and **]** | Smaller / bigger brush |
| Hold **B**, **N** or **M** and move the mouse sideways | Adjust the brush radius (B), strength (N) or falloff (M) live (version 0.2). The brush stays where it is, and **F** keeps focusing the viewport |
| **-** and **=** | Lower / higher strength (version 0.2) |
| **;** and **'** | Lower / higher falloff (version 0.2) |
| **,** and **.** | Lower / higher tip weight (version 0.2) |
| Ctrl + Z, Ctrl + Shift + Z or Ctrl + Y | Undo stroke, redo stroke |
| Esc while stroking | Cancel the stroke |
| Right and middle mouse button | Viewport navigation as usual (the brush does not react) |

## 5. Tools

<a href="assets/tools.jpg"><img src="assets/tools.jpg" alt="Cut, straighten, thin and add"></a>

| Tool | What it does |
|---|---|
| **Comb** | Drags the hair along the cursor. Roots stay pinned. *Keep segment length* lets the hair swing after the moved point instead of stretching. |
| **Smooth** | Relaxes curves towards the average of their neighbours. *Keep hair length* (on) keeps every segment at its length, so smoothing does not shorten the hair. |
| **Cut** | Scissors. Cuts every touched strand where it enters the brush (sphere) or along one line (plane, horizontal on screen or at a world height). The whole strand is tested, so a small brush between two control points cuts too. Options: keep root, jitter, keep at least, keep point count, soft edge. |
| **Clump** | Pinches hair together. Modes: pull to the brush axis, to the nearest guide, or to the middle of each clump. Options: start, shape, twist, noise. Ctrl spreads. |
| **Lift** | Pulls hair towards the camera or straight up. Ctrl pushes it back. |
| **Length** | Grows the touched curves. Ctrl shrinks them. *Extend or trim the tips* (default) lengthens the hair the way its end points and shortens it by trimming, so curls and waves keep their size; *Scale the whole hair* grows it about the root. |
| **Straighten** | Straightens curves along root to tip, keeping their length. |
| **Frizz** | Waves, curls or kinks. Curl size and frequency are adjustable. Hold the brush longer for a stronger pattern. |
| **Thin** | Deletes strands under the brush. Guides are never deleted. |
| **Guide** | Promotes the strands under the brush to guides. Ctrl removes guides (one always stays). |
| **Puff** | Stands the hair up at the roots along the scalp normal for volume. Ctrl lays it down flat. |
| **Slide (Beta)** | Moves whole hairs over the scalp, roots included. Tested on bound MetaHuman grooms. |
| **Add (Beta)** | Plants new strands on the scalp under the brush, shaped like the hair around them. Ctrl thins. Works on strands. |
| **Zone (Beta)** | Moves the hair under the brush into another hair group, so that the group can have its own simulation (see *Simulation zones*). Ctrl moves it back. |
| **Paint (Beta)** | Paints the colour and/or the roughness of the strands into the groom (see *Painting colour and roughness*). Ctrl paints the base values back, key **I** picks the colour under the brush. |
| **Grab** (new in 0.4) | Takes hold of the hair under the brush and drags it: what you grabbed follows the cursor until you let go, and dragging back puts it back. Strength 1 follows the cursor fully. *Keep hair length* lets the hair swing after the grabbed part. Works with Symmetry. |
| **Twist** (new in 0.4) | Swirls the hair around the brush centre as seen from the camera (a whorl, a twisted lock). Hold to keep turning, Ctrl turns the other way. *Speed* sets the degrees per second; a higher Tip Weight keeps the roots calmer. The hair keeps its length. |
| **Part** (new in 0.4) | Drag along the line where a parting should be (for example from the forehead back): every hair under the brush moves to the side of the line its root is on. A few passes clear it, Ctrl closes it again. *Width* sets the gap (a share of the radius), *Reach* how deep under the hair the brush gets to the roots. Part always moves guides and strands together. |
| **Hair Tie** (new in 0.4) | Ties the hair: ponytails, twin tails, half-up, bun, or a tie where you click (see *Hair tie*). |
| **Mask** | Paints which hair the other tools may edit (see section 8). |

Each tool shows its own options in the **TOOL OPTIONS** section of the panel.

<a href="assets/new_tools.jpg"><img src="assets/new_tools.jpg" alt="Curl, kink, puff and clump"></a>

<a href="assets/brushes_040.jpg"><img src="assets/brushes_040.jpg" alt="Grab, twist, part and paint, before and after"></a>

### Hair tie (new in 0.4)

Ties the hair into a ponytail, twin tails, a half-up, a bun or a braid, with a band on the head.

<a href="assets/hair_tie.jpg"><img src="assets/hair_tie.jpg" alt="Hair tie: low and high ponytail, twin tails, half up, bun and tie strength"></a>

<a href="assets/braids.jpg"><img src="assets/braids.jpg" alt="Braid, twin braids, flat twist and rope"></a>

<a href="assets/hair_tie_sim.jpg"><img src="assets/hair_tie_sim.jpg" alt="A ponytail in the hair simulation: falling without the hold, in its tie with it"></a>

<a href="assets/hair_tie_panel.jpg"><img src="assets/hair_tie_panel.jpg" alt="The Hair Tie options in the panel" width="420"></a>

**Three steps**

1. Select the character, open Groom Brush, press **Activate Mode** and pick **Hair Tie** (Shift+4).
2. Press a hairstyle button in **Tool options**: **Low ponytail**, **High ponytail**, **Twin tails**, **Half up**, **Bun**, **Braid** or **Twin braids**. The hair is tied at once. (Or click on the hair: it is gathered there.)
3. Fine tune with the sliders. When you are happy, press **Bake to Asset** and save the groom.

**Open it, tie it again**

* **Open** lets the chosen tie go for a while: the hair hangs free, the tie keeps its place and settings. **Tie again** closes it on the hair as it is then, so you can comb or cut in between. **Open all** / **Tie all again** do the same with every tie. **Ctrl + click** on a band in the viewport does the same as the button.
* **Delete tie** / **Delete all ties** remove a tie: the hair gets its shape back.
* **<** and **>** choose the tie the buttons and sliders change. Its band is marked yellow, an open tie is darker. Drag a band to move the tie.

| Setting | What it does |
|---|---|
| **Tie strength** | How tightly the hair is bound. High: a narrow, sleek bundle. Low: loose, with some droop and more volume. |
| **Keep the tie in simulation** | On (default): when the hair simulates, the tied hair stays in its band instead of falling, and the hair below it still swings. Untick to give the hair its own physics back. |
| **Bundle size** | Thickness of the bundle inside the band (cm). |
| **Volume** | Fullness the hair keeps on its way to the band. |
| **Hang down** | How soon the hair below the band falls. |
| **Fan out** | How far the tail opens. |
| **Keep waves** | How much of the waves and curls stay below the band. |
| **Ponytail below the band** / **Coil into a bun** / **Plait into a braid** | A hanging tail, a bun or a braid. |
| **braid: plait** / **flat twist** / **rope** | How a braid is woven. The hair of the band is split in three by the side it comes through. *Plait*: the three bundles pass in front of and behind each other (the classic braid). *Flat twist*: three strands on one line that turns over. *Rope*: three strands wound round each other. |
| **Braid width** | How far apart the three strands swing (1: about the width of the band). |
| **Braid crossings** | Distance between crossings. Lower: tighter braid with more crossings. |
| **Braid depth** / **Braid roundness** | How far the strands pass in front of and behind each other (0 flat), and how far they are lifted off the middle (round instead of a flat ribbon). |
| **Braid bumps** | A strand is thin where the others squeeze it in the middle and fat at the edge; 0 makes every strand a constant tube. |
| **Braid end size** / **Braid turn** | How big the braid is at its end, and how many turns its flat face makes over its length (so it is not thin from the side). |
| **Loose tip** / **Stray hairs** | The share of the braid at its end that stays unbraided, and the share of hairs that stray out of the weave. |
| **Show a band** | A band on the head: thin rubber band, hair elastic or scrunchie, in the **Band colour**. It is saved with the level. **Remove all bands of this character** takes them off. |
| **A click ties all hair** | On: a click gathers all the hair there. Off: only the hair under the brush circle. A painted selection mask always decides which hair is tied. |

Good to know

* Hair too short to reach the band stays as it is; the panel shows how many. The strands keep their length, and the roots do not move.
* With **Symmetry** on, a click makes one tie on each side.
* A tie can be opened, adjusted and deleted while Groom Brush is editing this groom; playing the level in between is fine. After you switch to another groom, reload the asset or leave the mode, the hair keeps the tied shape as ordinary edited hair; the bands stay on the character.
* **How the tie holds in the simulation:** the hair groups with tied hair get the *Groom Springs* solver with gravity preloading, a little stiffer near the roots and very soft further down: the shape stays while the hair below the band swings. A bun is held to the tip. Hair of the same group that is not tied keeps its groomed shape more firmly near the roots too. Press **Play** (or **Simulate**) to see it: the editor viewport shows the groomed shape. Deleting or opening the ties, or unticking the box, gives the groups their own physics back; after changing **Simulation** values of a held group, press Play again to check.
* Opening a groom later, the ties are gone but the hold stays with the tied hair; untick **Keep the tie in simulation** to release it.

## 6. Brush settings

<a href="assets/panel_brush.png"><img src="assets/panel_brush.png" alt="The BRUSH section of the panel" width="420"></a>

* **Radius** (cm), **Strength**, **Falloff** and **Tip Weight** shape the brush. A preview of the falloff is drawn in the panel.
* **Presets**: Soft, Sharp, Tips Only and Reset change only the brush values, never the groom.
* **Front side only** and **Front depth** keep a stroke on the visible side of the groom so the hidden back is untouched.
* **Projected falloff** reaches everything under the brush circle on screen, good for silhouettes.
* **Fast strokes**: when the cursor moves quickly, the brush fills in steps between two mouse positions along the hair surface, so a fast cut, comb or paint stroke does not skip over hair.
* **Scalp collision** and **Skin offset**: no brush pushes hair into the head. Points that would go under the skin are put back on it, to the offset you set. Hair that already is under the skin stays where it is.

### Curves: guides and strands

* **Guides** edits the guide curves (cyan). **Strands** edits the rendered strand curves (orange). Tick both to edit both.
* **Strands follow guides**: when only guides are edited, each strand follows its three nearest guides, like guide interpolation in Blender.
* **Hair groups**: choose which hair groups of the groom are edited (All, Only, or tick individual groups). **Fill Sparse** adds guides to groups that have too few.

### Pen

* *Pen pressure*: with a pen (drawing tablet, pen display) the brush follows the pressure. *Lightest touch* is how much of the brush is left at the lightest touch (1: pressure changes nothing); *Pressure changes the size* switches between strength and size. While the pen touches the screen the viewport text shows the pressure.
* It needs the engine's *Stylus Input* plugin (Groom Brush turns it on). The console command `GroomBrush.Pen` shows whether the pen is seen: windows listened to, packets and the last pressure.

### Update

* *Rebuild on stroke end* commits a stroke when you release the mouse. *Rebuild delay* batches quick strokes; *Wait longer when a rebuild is slow* makes the wait half of the last rebuild time (at most 1.5 s), and **Enter** shows the waiting strokes at once. *Keep binding when roots unchanged* keeps the binding of a bound groom (MetaHuman hair) while no curve is added or removed, so the hair does not disappear after a stroke: exact when no root moved, and after Slide (roots moved) every hair keeps following the skin it was on until the next bake brings the binding up to date. Thin, Add and Zone change the curves, so the binding rebuilds in the background: the editor stays usable and the hair is back after a moment. *Live rebuild while dragging (Beta)* updates during the drag at the cost of a full rebuild per interval.
* **Rebuild Groom** rebuilds the derived data and the binding from the current curves.
* **Bake to Asset** writes the edited curves into the groom asset and its Source description, so they survive saving and reloading.

<a href="assets/scalp_collision.jpg"><img src="assets/scalp_collision.jpg" alt="Scalp collision"></a>

## 7. Symmetry

<a href="assets/panel_symmetry.png"><img src="assets/panel_symmetry.png" alt="The SYMMETRY section of the panel" width="420"></a>

Turn on **Symmetry** and tick **X**, **Y** and/or **Z**. Every stroke is repeated mirrored across the enabled planes, on guides and strands. Two axes make three copies, three axes make seven. The planes can pass through the groom origin (the middle of the head for a MetaHuman groom) or through the centre of the groom's bounds. *Show planes* draws the planes and the mirrored brushes in the viewport.

<a href="assets/symmetry.jpg"><img src="assets/symmetry.jpg" alt="Symmetry"></a>

## 8. Selection mask

<a href="assets/panel_mask.png"><img src="assets/panel_mask.png" alt="The SELECTION MASK section of the panel" width="420"></a>

The mask works like Selection Paint in Blender: it limits which hair the other tools may change.

* Select the **Mask** tool (key 0) and paint. Ctrl + paint protects hair.
* **Invert**, **Protect All**, **Clear Mask**, **Grow**, **Shrink**, **Smooth**, **Whole Clumps** and **By Length** edit the selection.
* **Use mask** switches the limit on and off, **Show mask** and **X-ray** draw the selection, **Keep between sessions** stores the mask under `Saved/GroomBrush/Masks` of your project. The mask is never written into the groom asset.

<a href="assets/mask.jpg"><img src="assets/mask.jpg" alt="Selection mask"></a>

## 9. Groom actions

<a href="assets/panel_actions.png"><img src="assets/panel_actions.png" alt="The GROOM ACTIONS section of the panel" width="420"></a>

Actions work on the whole groom and can be undone with **Undo Stroke**.

* **Clump Strands to Guides**: pulls every strand onto its nearest guide. Sliders: Clump amount, start, shape, twist, noise. With **Live (Beta)** on, the groom follows the sliders and the button accepts the result. The groom needs guides; use the Guide tool or *Add Random Guides* first.
* **Assign Clump IDs**: every strand gets the clump ID of its nearest guide (Clump size, Clump seed). Unreal uses clump IDs for shading and simulation.
* **Add Random Guides** (percentage of strands) and **Set Guide Resolution** (control points per guide).
* **Guides to Strands** (new in 0.4): makes strands out of the guides of the ticked hair groups, the opposite of the Guide tool. **Strands per guide** 1 is an exact copy of every guide; more plant extra strands within **Spread** (cm) of the guide root that gather towards it at the tip. Width and colour come from the nearest strand (a fine default width if the group has no strands); a painted selection limits which guides are used; the guides stay.
* **Show all guides** draws every guide of the ticked hair groups. Unreal never renders guides, so this is the only way to see them.

<a href="assets/groom_actions.jpg"><img src="assets/groom_actions.jpg" alt="The hair and all its guides"></a>

### Simulation zones (Beta, added in version 0.2)

Unreal simulates the **guides** of a hair group, and the strands follow their nearest guides. The simulation settings (on or off, stiffness, ...) belong to a hair group, so a group simulates as a whole. With the **Zone** tool you move the hair under the brush into another hair group and give that group its own simulation: some parts of the hair move, other parts stay still.

1. Select the **Zone** tool. Tick the hair group the new zone is taken from (the first ticked group is used).
2. Press **New zone: simulated** or **New zone: still**. The next stroke creates the new hair group, with the settings of the source group and the simulation on or off.
3. Paint. The guides under the brush move into the new group, together with the strands that follow them. **Into** marks the group the brush paints into (the new one after the first stroke), **Back** the group Ctrl gives hair back to. Ctrl takes hair out of the Into group only.
4. The **Sim** box of every group switches its simulation (the hair physics of the groom asset). **Merge** moves all the hair of a group into the Back group and removes the group.

Things to know:

* Every stroke, every Sim switch and every merge is one Undo step. Undo also brings back the settings of the hair groups.
* A hair group keeps at least one guide and one strand.
* On a MetaHuman groom the binding rebuilds itself when the groups change. Save the groom asset and its binding asset.
* Sim only decides which hair groups use Unreal's hair simulation; the solver, gravity and wind are the ones of your groom and your level. Every hair group is drawn and shaded separately, so keep the number of groups small.

### Painting colour and roughness (Beta, added in version 0.3)

The **Paint** tool writes the colour and the roughness of every strand into the groom itself. The values are stored with the strands in the groom asset, so they stay after **Bake to Asset**, saving and reloading, and they work with any material that reads the hair attributes (Hair Attributes node).

1. Pick the **Paint** tool. Tick **Paint colour** and/or **Paint roughness**, choose the colour (click the colour field) and the roughness.
2. Paint over the hair. Strength and falloff work as with every brush; the selection mask, symmetry and Undo work too. **Ctrl** paints the **base** colour and roughness back; key **I** picks the colour under the brush.
3. **Root to tip gradient** gives every strand a colour that runs from the colour at the root to the **Tip colour** at the tip (for example a dark root with light ends).
4. Press **Show paint on the hair**: the hair then uses the Groom Brush hair material of the groom with *Use Groom Color* and/or *Use Groom Roughness* switched on, so the painted values are what you see. Without this the groom keeps its own material.
5. **Fill** sets every strand of the ticked hair groups to the paint, **Clear** removes the painted values again (the hair shows its material).

Good to know:

* Only strands carry colour and roughness. Guides have positions only.
* A groom that has no painted values yet gets the **Base colour** and **Base roughness** on every strand when painting starts, so unpainted hair does not turn black.
* MetaHuman's own hair materials colour the hair from melanin values and ignore the strand colour. The painted colour shows with the Groom Brush hair material (section 10).
* The hair redraws when the stroke ends (about a second on a dense groom).

### Simulation values per hair group (Beta, added in version 0.3)

The **Simulation** section shows the physics settings of one hair group at a time (pick the group with the numbered buttons). They are the same values as the *Hair Physics* settings of the groom asset, stored in the asset, and the groom takes them at once, also while the editor runs, so you can try a value and see the hair move.

* **Simulate this hair group** switches the simulation of the group on or off (as the *Sim* box of the group list does).
* **Stiff**, **Soft**, **Ponytail** and **Loose curls** are starting points for the values below.
* **Gravity** (share of the normal gravity), **Air drag**, **Wind speed** and **Wind direction**.
* **Bend stiffness** and **Stretch stiffness** (logarithmic sliders), their damping, **Strand thickness**, **Strand density**, **Sub steps** and **Iterations**.
* **Simulation strength from the root to the tip**: a gradient along every strand of the group. The bar shows it (bright is strong, dark is soft). **Root strength** and **Tip strength** (0 to 1) say how strongly the simulation holds the hair at the root and at the tip. The scale is logarithmic: 1 is the full stiffness of the group, 0.67 a tenth, 0.33 a hundredth and 0 a thousandth (the simulation breaks and the hair vanishes when the stiffness is exactly 0, so the value never gets there). Most of the visible change happens between 0 and 0.7, and the tip starts to whip in the wind below about 0.5. **Gradient curve** bends the gradient (1 is straight, below 1 the change is near the root, above 1 near the tip). Strength multiplies the bend stiffness of the group along the strand; tick **Also for the stretch stiffness** to give the stretch constraint the same gradient. **Even**, **Loose tip**, **Gentle tip** and **Loose root** set the gradient in one click. A low tip strength lets the ends swing while the root stays put; a low root strength lets the whole lock swing from the scalp.
* **Copy these values to all other groups** gives every other group the values of this one (whether a group simulates stays as it is).

Every change is an Undo step (changes in a quick row, such as a slider drag, are one step). Unreal stores the simulation per hair group, not per strand: to let one part of the hair move differently, move it into its own group with the **Zone** tool and set that group here.

### Hair cards (Beta, added in version 0.3)

<a href="assets/cards_tubes.jpg"><img src="assets/cards_tubes.jpg" alt="Strands, hair cards and tube hair"></a>

<a href="assets/panel_cards.png"><img src="assets/panel_cards.png" alt="The HAIR CARDS section of the panel" width="420"></a>

**Hair cards** make a light version of the hair for the distance, entirely inside the editor: no Python, no external tool, no installation. Every clump of the ticked hair groups becomes one flat strip that follows the middle of the clump and is as wide as the clump is, and the strands of the clump are drawn into the strip's part of a texture atlas: fine strands, thinner towards the tip, fading in at the root (a soft hairline) and out at the tip, each a little thicker or fainter than the next and leaning its own way (the highlights break up into strands), laid over each other so the coverage adds up where they cross. When a clump has fewer strands than **Strands per card**, more are made between them, spread over the whole width of the card. Strands start a little further along the card one by one, so the hairline is uneven instead of the straight edge of a card.

**Texture tiles** (24 by default) work the way the cards of the MetaHuman grooms are made (Unreal's card generator: about 20 tiles of 512 pixels wide on a 4096 atlas shared by about 2000 cards). The cards of a group share a few large strand textures, one per typical clump of the group: how many strands it has, how much it draws together towards the tip, how much and how often its strands wave and how much shorter its short strands are. From these the tile is drawn the way Unreal draws one: neat strands from the root to the tip, dense in the middle, ending at different lengths, a few flyaways, crisp and nearly opaque; dense tiles for the body of the hair, sparse ones for the outside. Every card takes the tile of the clump most like its own, every other card mirrored. The textures use Unreal's compact layout (a tangent and coordinate texture and a coverage, depth and seed texture, mask compressed): on a 4096 atlas that is about a quarter of the memory of the full layout. Groups of fewer than 3000 strands (brows, lashes) get at most 2048. Set the tiles to 0 for a cell of its own per card; painted colours in the atlas need that and switch the tiles off by themselves.

**The shape of the cards** follows the hair: a card lies in the layer of the hair (its width runs the way the strands of its clump spread most, so the hair keeps its outline instead of looking puffed up), it does not fan out towards the tip, and long or curved clumps get the rings they need (a ring every 0.6 cm and more where the clump bends, up to 48; **Rings** is the least a card gets).

**Layers** (2 by default): every card of hair longer than 2.5 cm gets a second card under it, a little closer to the head and wider. The scalp does not show between the cards any more and the hair gets depth. 1 makes half the cards.

The atlas holds the same data Unreal's own card generator writes: **coverage** (the opacity mask), **depth** (how far each strand lies in front of or behind the card), **tangent** (the strand direction in the card's tangent space), the **hair parameters** (the coordinate along the hair and a random value per strand) and the **colour**. The empty space around the strands is filled a few pixels wide so the lower mip levels stay clean. The strips and the textures are saved as assets and used as an extra **LOD** of the groom (Unreal's *Cards* geometry), so the engine switches to them by itself when the groom gets small on the screen. A group of a few thousand strands takes a fraction of a second.

The cards have a **real hair material**, `M_GroomBrush_HairCards`: the same melanin hair model as the Groom Brush strands material (Hair shading, melanin and redness, darker roots and lighter tips, a different shade per strand, grey strands, highlights, dye and ombre), read from the atlas. The coverage is a dithered opacity mask (soft strand edges with temporal anti aliasing), the depth pushes the strands behind the card plane back (the hair keeps volume where cards cross), and two settings make a flat card look like many fibres deep: **Color Depth** (the colour deepens where light passes several strands) and **Self Shadow** (strands behind the front ones and near the roots get less light). The cards take the colour of the strands material of the groom when they are built and again whenever a **Hair Material** preset or slider changes, so cards and strands match.

1. Tick the hair groups that should get cards (see *Hair groups*). Open **Hair cards (Beta)**.
2. Set **Cards per group** (more cards follow the hair more closely and cover the scalp better; groups with very many strands get about one card per 40 strands, up to 1200; a clump whose strands part, at a parting or a whorl, is made into two or more, so parted hair can get up to twice the planned number), **Rings** along a card, **Width** (how wide a card is made from the spread of its clump), **Strands per card** and **Strand thickness** (how fine or full the texture looks), the **Texture size** and **Switch size** (the screen size below which the groom shows the cards).
3. **Card LODs** (1 by default) set to 2 or 3 also builds lighter cards for further away: every further level has about a third as many cards as the one before, wider, in one layer, with a smaller texture, and it switches in at about half the screen size of the level before. They are added as the next LODs of the groom (`SM_<groom>_GBCards_G<n>_Far1`, `_Far2`); **Remove cards** takes all of them out.
4. Press **Build cards**. Pending edits are baked first, then the cards are made from the curves as they are now, saved in `Content/GroomBrush/Cards` (`SM_<groom>_GBCards_G<n>` and its textures per group) and added to the groom as a new LOD (the next free LOD, at most the 8th). The material is `M_GroomBrush_HairCards` (in `Content/GroomBrush/Materials`); every groom gets its own instance (`MI_<groom>_GBCards`) with the cards settings in the group *8 Cards and Tubes*: **Color Tint**, **Color Depth**, **Self Shadow**, **Strand Detail** (the strand lines along the cards, 0 to 2; 0: smooth cards), **Coverage Boost** (the mip levels of thin strands average the coverage down), **Dither** (1: soft dithered edges, 0: a plain mask) and **Depth Offset**.
5. Tick **Show the cards in the viewport** to look at them whatever the distance. **Remove cards** takes the LOD out of the groom again (the assets stay).
6. **Use the painted colours** (off by default) puts the strand colours you painted with the Paint tool into the atlas and shows them. Without it the cards take the hair colour of the strands material; the **Card tint** multiplies it (white: the same colour as the strands). A groom whose strands are plain white (the default of many importers) counts as unpainted.

Good to know:

* The cards are made from the curves at the moment you press the button. After editing press **Rebuild cards**. They are a LOD for the distance: close up the strands look better.
* Cards of a groom bound to a MetaHuman skin follow the skin (Unreal builds the card binding when the cards are added).
* A groom with few cards on a dense scalp shows bare spots between the cards: raise **Cards per group** or **Width**.
* Hair that grows out of the skin (stubble, short beards) is seen along its length: such clumps get a second card crossing the first, and short hair gets wider cards and fainter strands, so it does not show as single flakes. Very short stubble is still the weakest case for cards (MetaHuman itself uses a skin texture for stubble at a distance).
* Save the groom asset after building (the groom is changed, the cards, textures and material are saved by Groom Brush itself). If you also build **tubes**, build the cards first: the cards switch in before the tubes.
* A Blueprint with a **LOD Sync** component (MetaHuman) chooses the hair LOD by its own mapping. *Show the cards in the viewport* pauses the LOD Sync while it is ticked and starts it again when you untick it; nothing in the Blueprint or the level changes. In play the LOD Sync decides: map a face LOD to the card LOD there.
* **Make textures for existing cards (experimental)** does the texture step of Unreal's card generator for cards the groom already has (made by Unreal's generator, by hand, or here): the strands of the groom are projected onto the cards and drawn into the UV layout of the card mesh, in the texture layout of the cards entry (card default, mesh default or card compact). The new textures are saved in `Content/GroomBrush/Cards` and the cards entry is pointed at them; the old textures stay as assets, so you can point the entry back in the groom's details. It works best on cards that are long strips following a clump (like the ones made here). Groups with thousands of very small cards, such as Unreal's finest card LODs, come out rough: check the result before you keep it. Set **Cards LOD** to the LOD to do (-1 does every LOD that has cards).
* The cards are static geometry that Unreal deforms from the groom's guides the way it does for any hair cards; Groom Brush does not make simulation settings for them.

### Tube hair (Beta, added in version 0.3)

<a href="assets/panel_tubes.png"><img src="assets/panel_tubes.png" alt="The TUBE HAIR section of the panel" width="420"></a>

**Tube hair** makes a very light version of the hair for the distance: every clump of the ticked hair groups becomes one closed tube that follows the middle of the clump, as wide as the clump is and thinner towards the tip. The tubes use the same hair material as the cards and a strand texture made once for every groom (`T_GroomBrushTubeStrands_*` in `Content/GroomBrush/Cards`): every tube shows strands that wave a little, darker gaps between them and a tip that breaks up into strands of different lengths, in the hair colour of the strands material. The tubes are written as a static mesh per hair group and used as an extra **LOD** of the groom (Unreal's *Meshes* geometry), so the engine switches to them by itself when the groom gets small on the screen.

1. Tick the hair groups that should get tubes (see *Hair groups*). Open **Tube hair (Beta)**.
2. Set **Tubes per group** (more tubes follow the hair more closely and cost more), **Corners** around a tube (3 is a prism, 8 is nearly round), **Rings** along a tube, **Thickness** (how much of the clump a tube wraps), **Thinnest**, **Tip size** and **Switch size** (the screen size below which the groom shows the tubes).
3. Press **Build tubes**. Pending edits are baked first, then the tubes are made from the curves as they are now, saved as static meshes in `Content/GroomBrush/Tubes` and added to the groom as a new LOD (the next free LOD, at most the 8th). The material of the tubes is the hair cards material `M_GroomBrush_HairCards` and every groom gets its own instance of it (`MI_<groom>_GBTubes`).
4. Tick **Show the tubes in the viewport** to look at them whatever the distance. **Remove tubes** takes the LOD out of the groom again (the mesh assets stay).
5. **Use the painted colours** (off by default) gives the tubes the strand colours you painted with the Paint tool. Where the strands have no painted colour the tubes show the hair colour of the strands material; the **Tube tint** multiplies it.

Good to know:

* The tubes are **rigid**: they follow the head or the component, they do not simulate and they do not follow the strands when you brush later. After editing press **Rebuild tubes**. A groom that is bound to a MetaHuman skin keeps its binding; the tubes are attached the rigid way.
* Save the groom asset after building (the groom is changed, the tube meshes and the material are saved by Groom Brush itself).
* A Blueprint with a **LOD Sync** component (MetaHuman) chooses the hair LOD by its own mapping. *Show the tubes in the viewport* pauses the LOD Sync while it is ticked and starts it again when you untick it; nothing in the Blueprint or the level changes. In play the LOD Sync decides: map a face LOD to the tube LOD there.
* Unreal allows eight LODs per hair group. A groom that has all eight gives its last LOD to the tubes.

### Combine grooms (Beta, added in version 0.3)

<a href="assets/combine.jpg"><img src="assets/combine.jpg" alt="Hair only, then hair with eyebrows, eyelashes and stubble"></a>

<a href="assets/panel_combine.png"><img src="assets/panel_combine.png" alt="The COMBINE GROOMS section of the panel" width="420"></a>

**Combine grooms** puts hair groups of a second groom asset into a copy of the groom you are editing, so that a base hair and extra parts (a fringe, a beard, a bun, an extra layer) live in one groom asset. Neither groom is changed: the result is a new asset next to the base groom.

1. Pick the base groom as the target (the one you edit). Open **Combine grooms (Beta)**. The base groom (A) and its hair groups are listed.
2. Add the grooms to combine, as many as you like (a hair, eyebrows, eyelashes, a moustache, a beard, peach fuzz, a bun, a fringe):
   * press a **face set** for the usual parts in one click: **Full face** (eyebrows, eyelashes, moustache, beard), **Brows + lashes**, **Stubble** or **Goatee**; or
   * choose a **kind** (Hair, Eyebrows, Eyelashes, Mustache, Beard, Peach fuzz) and a groom of that kind, then press **Add**. The list shows **your own grooms** first: every groom asset in the folders of the **Search in** box (default `/Game`, several folders separated by `;`, sub folders included), sorted into a kind by its name or folder (a name with eyebrow, eyelash, mustache, beard or fuzz in it; every other groom is hair). After them come the **MetaHuman sample grooms of the engine** (untick **Engine samples** to hide them); or
   * select any groom asset (also your own) in the **Content Browser** and press **Add the groom selected in the Content Browser**.
   Every groom added is listed with its hair groups (strand and guide counts, whether they simulate) and a **Remove** button, and it appears in the viewport on the head of the target at once.
   **Up** and **Down** move a groom in the list, and the **^** and **v** buttons move one of its hair groups: the order of the list is the order of the hair groups in the new groom. Type a **new name** next to any hair group (also next to the groups of the base) to name it in the new groom; empty keeps the default name.
3. Tick the groups to take (all are ticked at first). The hair groups of the **base** groom are listed too (marked A): untick a base group to leave it out of the new groom. **Show the base hair (A)** hides or shows the hair of the target in the viewport, so you can look at the added grooms alone or together with A. Type a name for the **New groom** (empty: the name of the base groom with `_Combined`) and, if you like, a **Folder** (for example `/Game/Grooms`; empty: next to the base groom). The groom and its binding are saved there.
4. Choose the **part presets**: **no simulation for brows, lashes and fuzz** (eyebrows, eyelashes and peach fuzz stay on the face; moustaches, beards and hair keep the simulation of their sample) and a **colour of the added parts** (a hair colour preset of the Hair Material section for the hair, eyebrows, moustache, beard and fuzz you add, not the eyelashes; the default keeps the material of the sample).
5. Press **Combine into a new groom**. Pending edits of the base are written first. The base groups come first, then the ticked groups of every added groom as new hair groups with their own simulation, rendering, material and LOD settings. If the base groom has a binding, a binding for the new groom is built and saved too (same skin mesh and settings as the base binding).
6. With **Show the result on the target component** ticked (the default), the new groom and its binding replace the groom of the target component at once, so the hair shows in the level (Undo works; save the level to keep it). Without it, assign the new groom and its binding yourself in the details of the Groom component, once the groom has finished loading. A binding is only accepted together with a groom that is ready.

The new groom works with everything else in Groom Brush: brush, hair groups, simulation, **hair cards** and **tube hair** are made for all groups of the combined groom, and the cards and tubes follow the head with the binding.

A finished combination can be remembered as a **recipe**: type a name next to **Recipe** and press **Save**. The recipe keeps the grooms in the list with their ticks, order and names, the base group choices and the options, in `Saved/GroomBrush/CombineRecipes` of the project. **Load** builds the same list again on the current target, for example on another character.

**Check the fit of the target groom** measures every hair group of the target groom against the skin of its head and says which groups sit on the skin and which have roots away from it. After every combine the new groom is checked the same way and the result is part of the report.

Good to know:

* **Fit check:** when a groom is added, the panel reports how far its roots are from the skin of the head (median, 95 % and largest distance in cm). A fitted MetaHuman sample sits on the skin (median about 0.001 to 0.01 cm): eyebrows, eyelashes, moustache and beard land exactly where the grooms of a MetaHuman Character sit.
* **The head:** a groom that has a binding asset says for which head it was made. A groom made for the same head as the base is used as it is. A groom made for another head, such as the MetaHuman template head of the grooms in the MetaHuman content (`SKM_Groom_Head_Legacy01`), is **fitted to the head of the base groom** first, the way MetaHuman fits its grooms: the strands are deformed from the template head to your head. The fitted copy keeps strands only (its cards and meshes LODs are left out). A groom without a binding asset is used as it is: it must have been made for the same head.
* **Hiding in the viewport:** **Show the base hair (A)** hides or shows the whole hair of the target. Every hair group has a tick, and a group that is not ticked is hidden in the viewport (on the base hair and on the preview of an added groom) and left out of the new groom. Unreal has no switch for hiding a single hair group, so Groom Brush gives the strands of a hidden group a length of almost zero; the values come back when you tick the group again, press Clear, or combine.
* **Preview:** as soon as you add a groom (with a target groom active), it is shown in the viewport on the head of the target, fitted if it needed fitting, so you see how it sits before you combine. The **Preview in the viewport** checkbox switches it off. The preview is not saved.
* **Colours of cards and tubes:** the MetaHuman grooms keep a colour ramp from root to tip in their colour attribute (data for their material, not paint). Groom Brush recognises such ramps and gives cards and tubes the hair colour of the strands material instead, so they do not come out in rainbow colours. Hair you painted yourself keeps its colours. The melanin, redness, dye and grey amount of a MetaHuman hair material are read when the cards or tubes are built; build them again after changing the colour of that material.
* **MetaHuman LOD Sync:** a MetaHuman Blueprint with a LOD Sync component picks the hair LOD itself in play; map a face LOD to the card LOD there (see the cards section). The card and tube preview switches pause it while they are ticked.
* The cards and meshes entries of the added groups are copied with them (they are not made again). Material slots of the added groups that the base does not have are added to the new groom (a slot with the same name but another material gets the name of the other groom added).
* Every hair group is drawn and simulated on its own: the more groups, the more it costs. Keep the number of groups small.
* The other groom asset and the groom you added the groups to stay as they were: delete the new assets to undo.
* To show only some groups of the new groom, take only those groups when you combine, or switch off *Visible* of a group's LODs in the LOD settings of the new groom asset.

## 10. Hair material (Beta)

<a href="assets/panel_material.png"><img src="assets/panel_material.png" alt="The HAIR MATERIAL section of the panel" width="420"></a>

Pick a preset in **HAIR MATERIAL** to create a physically based strand material instance for the ticked hair groups. Presets include Jet Black, Chestnut, Caramel Brown, Golden Blonde, Platinum, Copper Red, Silver Grey, Pastel Pink and Ash Blue.

* The material instance is saved as `MI_<groom>_GroomBrushHair` in `/Game/GroomBrush/Materials/Instances`.
* Sliders: melanin, redness, roughness, grey strands, root and tip shading, highlights, per-clump variation, dye strength and ombre, specular, backlit and ambient occlusion.
* **Write into the groom asset** sets the material in the asset's material slots. Off: only the selected component is overridden.
* **Open Material** opens the instance with every parameter. **Restore Original** removes this component's overrides.
* The presets are tuned by hand and may change in an update.

<a href="assets/hair_material.jpg"><img src="assets/hair_material.jpg" alt="Hair material presets"></a>

## 11. Works on any strand groom

<a href="assets/any_groom.jpg"><img src="assets/any_groom.jpg" alt="Six different grooms"></a>

## 12. Blueprint and Python

The editor-only function library `GroomBrush` (category *GroomBrush*) can be called from Editor Utility Blueprints and Python: `ApplyBrushToGroom`, `CombGroom`, `SmoothGroom`, `ClumpGroomToGuides`, `AssignGroomClumpIDs`, `AddGroomRandomGuides`, `FillGroomSparseGuides`, `ResampleGroomGuides`, `GetGroomStats`, `StyleGroomRegion` (styles one part of the hair: front, back, top, sides, left, right or all; one undo step) and `UndoLastGroomStyle`. Brush defaults are stored in the project's editor config and can be changed in the Groom Brush settings.

### AI assistants (Unreal Engine 5.8 and later)

Groom Brush gives Unreal's AI toolset registry its own tools, so the Unreal Assistant and MCP clients (Claude Code and others) can style the hair from a sentence. Unreal marks these engine features as experimental.

1. **Edit > Plugins**: enable **Toolset Registry** and, for MCP clients, **Model Context Protocol**. Groom Brush works without them; then there are simply no AI tools. Restart the editor.
2. For an MCP client, start the server: type `ModelContextProtocol.StartServer` in the console (or turn on *Auto Start Server* in the plugin's settings) and connect your client to it as Unreal's documentation describes.
3. Open a level with a character that has hair and ask, for example, *"make the hair at the back clumpier"*, *"comb the hair back"*, *"give the top more volume"*, *"shorten the bangs a little"*, *"undo that"*, *"save the hair"*.

| Part | Meaning |
|---|---|
| all, front, back, top, sides | the whole head, the bangs and forehead, the back of the head, the crown, both sides |
| left, right | the character's own left and right |

Changes: clump, smooth, comb back / forward / down / left / right, volume, flatten, longer, shorter, straighten, frizz, thin. The amount goes from a little to a lot.

* Every change is one editor undo step (**Ctrl+Z**), also while the Groom Brush mode is open. A change made this way starts the brush's own stroke history again.
* The groom asset is changed in memory; it is saved when you ask for it or save it yourself. The sample grooms inside engine plugins are not changed: duplicate them into your project first.
* The parts are found from where the hair roots are, for a face that looks along +Y in the groom (MetaHuman and most grooms).

## 13. Tips and troubleshooting

* **"Select an actor that has a groom component with a groom asset"**: select the actor in the level first, then press Activate Mode.
* **Nothing changes under the brush**: check that *Guides* or *Strands* is ticked under CURVES, that the hair group is ticked, and that *Use mask* is not hiding the area. If a Groom Cache is assigned, tick *Ignore groom cache*.
* **The brush ring is below the hair you see** (a hairstyle made for another head, for example a MetaHuman sample style on your character): Groom Brush moves the curves to where the hair is drawn, by the way the two heads stand. The log line "the hair was made for another head ... moved by" shows the shift. `GroomBrush.TransferOffset 0` switches it off.
* **The hair moves in big pieces**: the groom has few guides. Use *Fill Sparse* or *Add Random Guides*, or edit *Strands* directly.
* **Clump has no effect**: the groom needs guides to clump onto.
* **Part does nothing**: it works while the cursor moves; drag along the line instead of clicking. Raise *Reach* if the roots are deeper than the brush gets.
* **Slide and Add are Beta**: Slide is tested on bound MetaHuman grooms. Check the result and use Undo Stroke if it is not what you want.
* **Zone moves nothing**: the brush must be over guides of a hair group that has at least two guides, the group must be ticked in the list, and the Into group (New zone or Into) must be set. A group is never emptied.
* **The cards do not show in the viewport**: tick *Show the cards in the viewport* (it works on MetaHuman characters too). In play a LOD Sync component (MetaHuman) picks the LOD, map a face LOD to the card LOD there.
* **The tubes do not show in the viewport**: tick *Show the tubes in the viewport* (it works on MetaHuman characters too). In play a LOD Sync component (MetaHuman) picks the LOD, map a face LOD to the tube LOD there.
* **The painted colour does not show**: press **Show paint on the hair** (the hair needs the Groom Brush hair material with *Use Groom Color* on). MetaHuman's own hair materials ignore the strand colour.
* **Performance**: lower the brush radius, turn off *Live rebuild while dragging* and leave *Keep binding when roots unchanged* on.

## 14. License

Groom Brush is commercial software, distributed through Fab under the Fab license.

Copyright 2026 Chamiseul Studio Ci. All Rights Reserved.
