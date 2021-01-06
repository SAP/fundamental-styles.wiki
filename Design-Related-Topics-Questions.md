## Sprint 53

### Bar (in page?)
On the Page specs page, under the "Bar Design in Page" section, the "Dark" mode save buttons are styled uniquely (lighter hue and black text). However there is no specification for this on either the button, bar or page specs.

### Time
Spec screenshots indicate that in high contrast, middle row of selected times receive a border (white in this example), but the text specification says these slider items should only receive a border on hover state

### Toolbar
Spec screenshots for Quartz Dark show the toolbar with info/active has black text - specs do not mention a different text color

### Product Switch - 
interactive states on HCW/HCB. Should this border be on all of them, or only in selection mode - [PR](https://github.com/SAP/fundamental-styles/pull/2014)
![image](https://user-images.githubusercontent.com/26483208/103668561-866e2500-4f77-11eb-8e73-ab9f74481859.png)

### Generic Tile (Slide Tile)
Element A - Transparent background layer on tile image. Has `background-color: --sapBlockLayer_Background` which results in #000000 in Quartz Light. It has opacity 0.85

Element B - title and subtitle area. The title (text) has color `--sapTile_TitleTextColor` which results in #32363A. The subtitle has  `--sapTile_TextColor` which results in #6A6D70. The final result in Quartz Light is a dark grey text on black background with 0.85 opacity. 

Text-shadow for HCW looks weird
