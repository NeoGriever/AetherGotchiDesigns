# AetherGotchi Designs

Place 130 × 150 PNG designs in `designs/`. Each filename ends in `_vN.png`, where `N` is a positive integer. The PNG contains 30 pixels of editable space around the original 70 × 90 device area. The gallery crops its preview to the occupied ID mask. Its `Aethergotchi` iTXt metadata contains the 130 × 150 mask and primary and secondary textures, button centers, and optional 136 × 136 display texture. `buttonTextures` can contain one 4 × 4 PNG for all buttons or three separate PNGs. Two entries use only the first. `lcdBg` and `lcdInk` set the display background and active pixels. `lcdInactive` sets inactive menu pixels and accepts `#RRGGBB` or `#RRGGBBAA`.

The plugin checks the GitHub directory when the gallery opens. It downloads only versions absent from the local cache and shows the latest version of each design.
