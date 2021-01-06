## Sprint 53

### Bar (in page?)
On the Page specs page, under the "Bar Design in Page" section, the "Dark" mode save buttons are styled uniquely (lighter hue and black text). However there is no specification for this on either the button, bar or page specs.

<img width="617" alt="Screen Shot 2021-01-06 at 3 07 02 PM" src="https://user-images.githubusercontent.com/2471874/103824274-d65cf280-5030-11eb-8f8e-10d9a8dfa110.png">

### Time
Spec screenshots indicate that in high contrast, middle row of selected times receive a border (white in this example), but the text specification says these slider items should only receive a border on hover state

<img width="979" alt="Screen Shot 2021-01-06 at 10 10 20 AM" src="https://user-images.githubusercontent.com/2471874/103798752-62f2bb00-5007-11eb-9819-36085b0df7c6.png">

### Toolbar
Spec screenshots for Quartz Dark show the toolbar with info/active has black text - specs do not mention a different text color

<img width="374" alt="Screen Shot 2021-01-06 at 10 57 19 AM" src="https://user-images.githubusercontent.com/2471874/103803548-f333fe80-500d-11eb-968b-4fe96cd09755.png">

### Product Switch - 
interactive states on HCW/HCB. Should this border be on all of them, or only in selection mode - [PR](https://github.com/SAP/fundamental-styles/pull/2014)
![image](https://user-images.githubusercontent.com/26483208/103668561-866e2500-4f77-11eb-8e73-ab9f74481859.png)

### Generic Tile (Slide Tile)
Element A - Transparent background layer on tile image. Has `background-color: --sapBlockLayer_Background` which results in #000000 in Quartz Light. It has opacity 0.85

Element B - title and subtitle area. The title (text) has color `--sapTile_TitleTextColor` which results in #32363A. The subtitle has  `--sapTile_TextColor` which results in #6A6D70. The final result in Quartz Light is a dark grey text on black background with 0.85 opacity. 

Text-shadow for HCW looks weird
