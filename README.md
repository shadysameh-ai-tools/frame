# Frame

A touch-first design tool for phones. Frames, shapes, text, images, layers, components and variants, variables, sections, pan and zoom, export to PNG, SVG and PDF, and version history, all on one canvas you drive with your finger.

This repository hosts the app's release builds and the small version file the app checks for updates. The app source is not published here.

## Install

1. Open **[Releases](https://github.com/shadysameh-ai-tools/frame/releases/latest)** and download the APK attached to the newest release.
2. Open the file on your phone. Android asks once to allow installing from this source.
3. Requires Android 10 (API 29) or newer.

## Updates

Frame checks [`version.json`](https://github.com/shadysameh-ai-tools/frame/blob/main/version.json) when it opens. When a newer build is published, an update card appears on the home screen: it downloads the APK from the latest release and opens the system installer. Nothing else is sent anywhere.

Settings also has **Check for updates**: it ignores the card's Later button, and reports the installed version, whether an update is available (with an Install update button), or why the check could not run.

## What is in here

| Path | Purpose |
| --- | --- |
| `version.json` | Update manifest: version code, version name, APK URL, one-line note |
| Releases | Signed APKs, one per version |

## Version history

| Version | What changed |
| --- | --- |
| 0.9.65 | Fixes the app closing on open after the package change. |
| 0.9.64 | Published as com.shadystudio.frame under Shady Studio. Install by hand once; the old package cannot update into it. |
| 0.9.63 | The + belongs to the Frame tool: it shows only while the tool is active over a frame, on all four sides. |
| 0.9.62 | The + handle sits on all four sides of a selected frame. |
| 0.9.61 | Group to frame and back, a frame shows its overflowing children, group rows drag from Layers, a second tap on a row enters it, and frame-only rows hide for a group. |
| 0.9.60 | The Radius and Count grips read a vertical drag again: up increases, down decreases, radius floors at 0 and count at 3. |
| 0.9.59 | Individual corners, one field per corner, on a polygon, a star and a triangle. |
| 0.9.58 | The Radius grip works on a polygon and a triangle: any drag direction, and the rounding is drawn instead of only stored. |
| 0.9.57 | No corner grips on a frame; its corner radius fields stay in the panel. |
| 0.9.56 | The width x height badge follows a resize as well as a drag-out, on a frame and on any selected shape. |
| 0.9.55 | Polygon and star use two grips like Figma, Radius on top and Count on the right, each with a live badge while dragging. |
| 0.9.54 | Corner grips on polygons, stars and triangles too, a single Sides field, and the Shape section moved below the corner controls. |
| 0.9.53 | Corner grips you can drag to round a corner, and a draggable point bar and pen Done that remember their place. |
| 0.9.52 | Shape tools: polygon with a side count, star points/ratio/round, ellipse arcs, numeric dash length and gap, two-ended arrows, point editing for polygons and stars, a size badge while dragging a shape out, and value lists that open as dropdowns. |
| 0.9.51 | Picking a point no longer flattens a curve, and dragging a point carries its handles with it. |
| 0.9.50 | The pen's Done control moved to the top right of the canvas so it never covers the sheet or the layer name. |
| 0.9.49 | Curves with the pen: press and drag while placing a point to pull out a handle; point editing now works on pen paths, with draggable curve handles. |
| 0.9.48 | The point-editing bar fits its buttons at any width, so nothing is clipped; otherwise the same as 0.9.47. |
| 0.9.47 | Edit a sketch's points: tap a point, drag it, add one, delete one. The Style tab's Ends and Line controls now sit under their own captions. |
| 0.9.46 | The pencil: smoothed strokes, the tool stays armed after a stroke, round/flat/square ends, solid/dashed/dotted lines, a stroke colour that shows on a dark background, and line width 0.5 to 100. |
| 0.9.45 | Only a frame on the canvas draws its name; a frame inside another frame shows no label at any depth. |
| 0.9.44 | The + on a frame duplicates cleanly: the original keeps its layers, the copy's layers stay inside it, and a nested frame duplicates inside its parent. |
| 0.9.43 | Fit to content, arithmetic in the W and H fields, ungroup a frame, the + on a frame's edge that duplicates it and nudges the others, bold top-level frames in Layers, and the canvas frame name now follows the selection colour. |
| 0.9.42 | Selection colour follows Figma: green for a plain object, purple kept for components, instances and their layers, across the outline, handles, name label, Layers list and panel. |
| 0.9.41 | Component instances now show the component's layers and follow every change to it; switch a variant on an instance; set text, show/hide and instance-swap properties per instance. |
| 0.9.40 | Frames and shapes can take an image as their fill (cover or fit) from the Style tab, polygons have a Sides count from 3 to 24, and four new fonts are bundled: Cairo (which covers Arabic), Space Grotesk, Playfair Display and Bebas Neue. |
| 0.9.39 | A real layer tree: a layer inside a frame paints inside that frame's slot, so it can never appear above a frame that sits above its frame in the panel, and older projects store their parents once on open; drag a layer onto a frame row in the layers panel to nest it, with the frame row highlighted while you hover and dragging back out still taking it out; new frames clip their children by default (the Clip content toggle still turns it off, older frames keep what they had) and clipping now holds in the thumbnail and the SVG export |
| 0.9.38 | Find and replace has its own sheet, opened from View or quick actions, holding Find, Replace with, a live match counter, Replace and Replace all; the empty-Find guard only fires on a Replace tap and puts the cursor in Find; the Layers panel is back to searching layer names only with its counter and header unchanged |
| 0.9.37 | Interim build: the replace guard no longer dead-ends when Find is empty and the quick action opens the panel; superseded the same day by 0.9.38, which moves Find and replace into its own sheet |
| 0.9.36 | Quick actions order themselves by what is selected and keep a Recent group of the commands used last; the zoom chip opens presets (fit, selection, 25/50/100/200 percent) with a pixel grid toggle; the object menu resets a cover back to the automatic thumbnail; guides drop out of the ruler or by a typed position, are stored per page, snap while dragging and hide from View; Outlines view draws every layer as a thin stroke; the layers panel finds and replaces text inside text layers |
| 0.9.35 | Pick mode has a live indicator: a swatch bubble above the finger with the colour under it and its hex, drawn over the canvas so the sampled pixel is always the artwork; a check applies that colour and a cross cancels without changing it, and the selection outline is hidden while picking |
| 0.9.34 | The eyedropper is the app's own: it collapses the panel and takes the colour from one tap on the canvas, on every tap instead of once per app launch; the button reads Cancel while picking and a second tap puts everything back without changing the colour |
| 0.9.33 | One stroke Position control instead of two, hidden for lines and arrows where it means nothing; the duplicated Opacity and W/H row removed from the multi-select panel; opening the eyedropper or the system colour dialog collapses the properties sheet and shrinks the colour panel so the canvas is visible, and the panel comes back on the picked colour while a cancelled pick leaves the colour alone |
| 0.9.32 | Text alignment now reaches the SVG export and the thumbnail; per-corner radii behind an Individual corners toggle; a Blend picker with the full set of blend modes; a Selection colours list that edits a colour everywhere in the selection; Use as mask and Release mask, honoured in the canvas, thumbnails and export; multi-select gains Distribute H, Distribute V, Tidy up and a shared block for fill, opacity, width and height |
| 0.9.31 | A frame name no longer parks on the edge of the screen: a label is dropped once its frame scrolls off the canvas instead of being pinned to the left edge; rail labels start off by default (View > Rail labels turns them on); the File sheet is now called File preferences in the top menu, quick actions and the sheet header |
| 0.9.30 | Find in the layers panel filters layers by name and type with a result count; Collapse all in the same header; Minimize UI hides the top bar, dock and rail and leaves one restore button, remembered per project; labels under the rail buttons with a View toggle; Select in the layers header adds and removes layers without the dock Multi mode; one File sheet with rename, version history and export |
| 0.9.29 | The frame sizes left the Frame menu, which is now Frame, Section and Slice only; the frames list that opens on a long press on Frame lists every size as one row with its dimensions on the right, grouped by Phone, Tablet, Desktop, Watch, Presentation, Social and Paper, with iPad 768x1024, Laptop 1440x900 and Watch 184x224 added |
| 0.9.28 | The Frame menu opens from a small chevron beside the Frame button instead of a badge on it; the device sizes are listed straight in that menu in the same name-and-size rows, with no DEVICE SIZES heading; Section left the Insert menu; Section and Slice are armed by the tap and sized by the drag, and a tap on the canvas leaves nothing behind |
| 0.9.27 | Tapping Frame in the dock draws a frame again in one tap, and a chevron on the button opens the menu with Frame, Section and Slice |
| 0.9.26 | Quick actions now lists every command the app has, 66 of them, grouped under Create, Select, Arrange, Text, File, View and Components, so multiple selection, the aligns, bring and send, Fill, Bold and the rest are all findable; the Frame button in the dock opens a menu holding Frame, Section and Slice, and Slice left the Shapes sheet |
| 0.9.25 | Slice tool that exports its own region; text tap for auto width and drag for a fixed box; Quick actions searches components and library assets; comments with pinned threads and resolve; View > Canvas background entry |
| 0.9.24 | Removes the 0.9.23 canvas background feature at his request; canvas background is back to the theme colour, files saved with 0.9.23 still open |
| 0.9.23 | Canvas background per page: pick a colour with Frame's own picker or a typed hex, set its opacity, hide it to fall back to the theme, saved with the file and inherited by new pages |
| 0.9.22 | The component set frame keeps a fixed padding in canvas units, so it no longer grows and shrinks with zoom; its dashed border is snapped to whole device pixels so the thickness is identical at every zoom; crowded layer labels are dropped instead of piling up |
| 0.9.21 | Layer labels no longer overlap at low zoom; the component set border is fixed on screen at every zoom with a dash period that follows the box size; Quick actions gets its own top-bar button and closes with X, Escape or a tap outside; Versions moved into the File menu; styles removed and the Variables "Font" entry renamed to Text; Assets lists Components before Uploads and uses small thumbnails |
| 0.9.20 | Export PNG, SVG and PDF of a selection or the whole page, and copy as image; version history with restore; named color and text styles; component libraries shared across projects; sections; quick actions command search; the component set border keeps the same thickness at every zoom |
| 0.9.19 | Set border hugs the variants at every zoom; variant labels hide when they do not fit |
| 0.9.18 | Components lists show only the open project's components |
| 0.9.17 | Variant set label follows the component name; set border no longer crosses labels |
| 0.9.16 | Change a property's layer, Reset overrides on instances, delete a whole variant property |
| 0.9.15 | Several variant properties per component (a new property name makes a new property); deleting a variant removes it from every dropdown |
| 0.9.14 | Several properties per component (variant, switch, text, swap); floating dropdowns; Detach button; panel no longer hidden by the tab bar |
| 0.9.13 | Inline Property dropdown, rename property and variant, name them when adding, object menu scrolls to the end |
| 0.9.12 | Variant set in a dashed purple border; Properties section on components and instances with a Property 1 dropdown to pick the variant |
| 0.9.11 | Variant set drawn inside one purple border; Component tab has a State row (Default, variants, +) instead of Add variant; double tap on a frame or group selects the child under the finger |
| 0.9.10 | Check for updates asks for a fresh version file and cross-checks it with the latest release; a stale file now gives a "could not confirm" message instead of "latest version" |
| 0.9.9 | Add variant in the Component tab: a new variant master sits under the set, instances switch variant from their Component tab; text set to Fill container now reaches the edge; dragging an unselected object pans the canvas instead of moving it; Select component is now Go to main component |
| 0.9.8 | Component tab on instances: which component it belongs to plus Select component; Insert instance stays on components |
| 0.9.7 | Instance badge in the object panel reads INSTANCE plus the component's name; components keep COMPONENT |
| 0.9.6 | Linked instances: purple on the canvas and in Layers, follow the component, Detach instance in the object and layer menus |
| 0.9.5 | Canvas label shows the component's own name; Insert instance in the component menu and the Component tab |
| 0.9.4 | Component tab in the object panel (Update / Remove component); components no longer listed in Uploads |
| 0.9.3 | Component badge is a purple row inside the object panel; creating a component stays on the canvas; Check for updates in Settings |
| 0.9.2 | Component badge above the object panel; components are purple on the canvas |
| 0.9.1 | Create component: the selected object lands in Assets > Components with its name and thumbnail, and its menu shows a Component badge |
| 0.9 | Create component in the object menu; update card in English |
| 0.8 | In-app update card: download and install a new build without leaving the app |
| 0.7.2 | Back to the 0.7 behaviour; older projects open and convert silently |
| 0.7 | Home layout and canvas fixes |

## Notes

- Every build is signed with the same key, so an update installs over the previous version and keeps your projects.
