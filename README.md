# ComfyUI Custom Node Colors

This extension adds additional color options for ComfyUI nodes, making it easier to customize and organize your workflows visually.

Based on Material Design color palette principles.

## Features

Adds 19 new Material Design-inspired color schemes for nodes:

| Color Name | Preview |
|------------|---------|
| mw_red | ![Red](https://placehold.co/35x35/B71C1C/FFFFFF?text=\n) |
| mw_pink | ![Pink](https://placehold.co/35x35/880E4F/FFFFFF?text=\n) |
| mw_purple | ![Purple](https://placehold.co/35x35/4A148C/FFFFFF?text=\n) |
| mw_deep_purple | ![Deep Purple](https://placehold.co/35x35/311B92/FFFFFF?text=\n) |
| mw_indigo | ![Indigo](https://placehold.co/35x35/1A237E/FFFFFF?text=\n) |
| mw_blue | ![Blue](https://placehold.co/35x35/0D47A1/FFFFFF?text=\n) |
| mw_light_blue | ![Light Blue](https://placehold.co/35x35/01579B/FFFFFF?text=\n) |
| mw_cyan | ![Cyan](https://placehold.co/35x35/006064/FFFFFF?text=\n) |
| mw_teal | ![Teal](https://placehold.co/35x35/004D40/FFFFFF?text=\n) |
| mw_green | ![Green](https://placehold.co/35x35/1B5E20/FFFFFF?text=\n) |
| mw_light_green | ![Light Green](https://placehold.co/35x35/33691E/FFFFFF?text=\n) |
| mw_lime | ![Lime](https://placehold.co/35x35/827717/000000?text=\n) |
| mw_yellow | ![Yellow](https://placehold.co/35x35/F57F17/000000?text=\n) |
| mw_amber | ![Amber](https://placehold.co/35x35/FF6F00/000000?text=\n) |
| mw_orange | ![Orange](https://placehold.co/35x35/E65100/FFFFFF?text=\n) |
| mw_deep_orange | ![Deep Orange](https://placehold.co/35x35/BF360C/FFFFFF?text=\n) |
| mw_brown | ![Brown](https://placehold.co/35x35/3E2723/FFFFFF?text=\n) |
| mw_gray | ![Gray](https://placehold.co/35x35/212121/FFFFFF?text=\n) |
| mw_blue_gray | ![Blue Gray](https://placehold.co/35x35/263238/FFFFFF?text=\n) |

## Installation

1. Navigate to your ComfyUI custom_nodes directory
2. Clone or download this repository into a subfolder
3. Restart ComfyUI
4. The new colors will be available automatically

## Usage

1. Right-click on any node
2. Select "Colors" from the context menu
3. Choose from the new "mw_" color options

## Why This Extension?

[Original Reddit thread](https://www.reddit.com/r/comfyui/comments/1b79xaa/i_made_this_make_it_easier_to_change_node_colors/)

I couldn't find any existing extension with this specific functionality, and since I needed this feature back here it is.

Since now ComfyUI frontend is packaged as a pip package, directly modifying node colors right in the code is more difficult.

This extension provides a simple, safe way to add or customize node colors by safely extending the existing color palette.

## Todo

Some JS based color picker may be handy. Will see what I can do.

## Compatibility

Should have no issues.