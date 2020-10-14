## Implications for Fiori 3 High Contrast Themes
The Fiori 3 design specification supports a High Contrast Black and High Contrast White theme. See https://wiki.wdf.sap.corp/wiki/pages/viewpage.action?pageId=2144577961.

However, when a Windows High Contrast Mode user opens any SAP site or app on the web, the underlying SAP theme (high contrast or otherwise) will not matter as it (i.e. the styles) would be replaced by the native high contrast settings with a limited color palette configure by the user at the OS level (see next section). Hence, if we plan to support this mode, we have to make sure that all the SAP UI5 designs (high contrast or otherwise) comply with the minimum required accessibility standards and follow the best practices for HCM, proposed here. We should plan to support this mode since expecting the user to disable native Windows HCM when using SAP products and using the SAP Theme instead is not optimal.
If we do not want to support Windows HCM, we may also figure out if there is a way to
1. Know if Windows HCM is enabled in the browsers
2. Skip the Windows HCM for SAP website/web app pages
3. Apply Fiori 3 HCM themes instead.

The above would be analogous to how apps support 'Dark Mode' and switch to 'Dark Mode' if it is applied at an os level in macOS.

## Windows High Contrast Mode
We tested the state of fundamental-styles (v0.8.1) components [found here](https://sap.github.io/fundamental-styles/components/index.html), in Internet Explorer (v11.778.18362.0) with Windows High Contrast Mode (HCM) enabled (`Alt` + `Left Shift` + `Print Screen`). For consistency, we checked with the default `High Contrast Black` theme.

[Screenshot of Windows High Contrast Mode Settings Screen](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Windows%20HCM%20Settings.png?csf=1&web=1&e=5YzFfn)

## macOS High Contrast Mode
The high-contrast mode in macOS does not alter the style of webpages in any of the browsers, hence we have not tested this in macOS HCM. macOS has an 'inverted colors' mode which simply inverts the colors on the display hence below criteria is expected to be satisfied as is. Using Edge (Chromium-based) on macOS does not bring the native Windows HCM features with it. 

## Testing Windows High Contrast Mode without Windows
A number of CSS files have been provided when running Storybook in development mode to simulate Windows High Contrast Mode. These can be accessed by using the "CSS resources" addon in Storybook and selecting the desired file corresponding to the theme you wish to test (`windows-hcm-1.css`, `windows-hcm-2.css`, `windows-hcm-black.css`, `windows-hcm-white.css`).

## Proposed criteria and accessibility best practices
We checked for the following criteria for high contrast mode ([source](https://www.boia.org/blog/give-yourself-an-accessibility-test-turn-on-high-contrast)):
- [ ] Minimum contrast requirements (AAA Compliance) for text are met
- [ ] All elements are still visible, i.e. no loss of critical controls and information
- [ ] Focus states of all elements/controls are clearly visible
- [ ] Readability of text in all links, buttons, and controls isn't affected
- [ ] Images - including icons, should not change the information they convey

## Findings

### Buttons

**Design Types**

Due to the reduced color palette in the HCM, it is not possible to visually distinguish between a ghost, positive, negative, attention, and positive buttons because they rely solely on color. This qualifies as a loss of information.


[Screenshot of Fundamental Styles button types](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Button%20types.png?csf=1&web=1&e=Binrm3)

[Screenshot of fundamental-styles button types in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Button%20types%20HCM.png?csf=1&web=1&e=UJfCud)


**Segmented Button (Previously know as button group)**

Due to the reduced color palette in the HCM, it is not possible to visually distinguish between active and inactive buttons in a button group. This qualifies as a loss of information.

[Screenshot of Fundamental Styles segmented button](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Segmented%20Button.png?csf=1&web=1&e=ZevOPB)

[Screenshot of Fundamental Styles segmented button in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Segmented%20Button%20HCM.png?csf=1&web=1&e=2148fj)


**Button States**

Due to the reduced color palette in the HCM, it is not possible to visually distinguish between the normal and selected state of all buttons types. This qualifies as a loss of information.

[Screenshot of Fundamental Styles button states](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Button%20States.png?csf=1&web=1&e=SEnjNn)

[Screenshot of Fundamental Styles button states in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Button%20States%20HCM.png?csf=1&web=1&e=lC0SdS)

### Form

**Input States**

Due to the reduced color palette in the HCM, it is not possible to visually distinguish between the normal, success, error, warning, and information states of all inputs (textbox, textarea, radio buttons, and checkboxes) because they rely solely on color. This qualifies as a loss of information.

[Screenshot of Fundamental Styles form input states](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Form%20Input%20Field.png?csf=1&web=1&e=xJyast)

[Screenshot of Fundamental Styles form input states in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Form%20Input%20Field%20HCM.png?csf=1&web=1&e=2xcsQ5)

**Select**

The arrow on the select control is not visible in HCM. This qualifies as a loss of information.

[Screenshot of Fundamental Styles select control](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Form%20Select.png?csf=1&web=1&e=J223El)

[Screenshot of Fundamental Styles select control in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Form%20Select%20HCM.png?csf=1&web=1&e=VzVNTE)

### Input Group

**Input with actions**

The focus ring, on the input actions, is barely visible in normal mode and completely invisible in the HCM.

[Screenshot of Fundamental Styles input group with actions, keyboard focus on action](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Input%20with%20action%20focus.png?csf=1&web=1&e=MQGazT)

[Screenshot of Fundamental Styles input group with actions, keyboard focus on action in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Input%20with%20action%20focus%20HCM.png?csf=1&web=1&e=B8pOsq)

**States**

Due to the reduced color palette in the HCM, it is not possible to visually distinguish between the normal, success, error, warning, and information input group states because they rely solely on color. This qualifies as a loss of information.


[Screenshot of Fundamental Styles input group states](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Input%20Group%20States.png?csf=1&web=1&e=eEe6Td)

[Screenshot of Fundamental Styles input group states in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Input%20Group%20States%20HCM.png?csf=1&web=1&e=WEIeBm)

**Number Spinner**

The focus ring, on the number spinner arrows, is barely visible in normal mode and partially invisible in the HCM such that it is not possible to understand which spinner arrow is focused through visual perception.

[Screenshot of Fundamental Styles number spinner](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Number%20Spinner.png?csf=1&web=1&e=Z8fTso)

[Screenshot of Fundamental Styles number spinner in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Number%20Spinner%20HCM.png?csf=1&web=1&e=dmR6un)

### Tabs


**Selected Tab**

Due to the reduced color palette in the HCM, it is not possible to visually distinguish between the normal and selected/active tab because they rely solely on the bottom-border-color. This qualifies as a loss of information.

[Screenshot of Fundamental Styles selected tab](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Selected%20Tab.png?csf=1&web=1&e=krRgqt)

[Screenshot of Fundamental Styles selected tab in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Selected%20Tab%20HCM.png?csf=1&web=1&e=cY9eXM)

**Tab Icon Only Cozy Mode**

Due to the reduced color palette in the HCM, it is not possible to visually distinguish between the normal and selected/active tab in icon only cozy mode because they rely solely on the bottom-border-color. This qualifies as a loss of information.

[Screenshot of Fundamental Styles Tab Icon Only Cozy Mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Tabs%20Icon%20Only%20Cozy%20Mode.png?csf=1&web=1&e=QUaLr9)

[Screenshot of Fundamental Styles Tab Icon Only Cozy Mode in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Tabs%20Icon%20Only%20Cozy%20Mode%20HCM.png?csf=1&web=1&e=yDhzZD)

**Semantic tabs**

Due to the reduced color palette in the HCM, it is not possible to visually distinguish between the different types of semantic tabs nor the selected/active tab, because they rely solely on the button color and bottom-border-color. This qualifies as a loss of information.

[Screenshot of Fundamental Styles Semantic tabs](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Semantic%20Tabs.png?csf=1&web=1&e=bp12Ho)

[Screenshot of Fundamental Styles Semantic tabs in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Semantic%20Tabs%20HCM.png?csf=1&web=1&e=u7fnNu)

### Asset Upload

**Focus state**

We use a dotted line to indicate focus everywhere. However, the asset upload widget already has a dotted border in its un-focused state. It has a solid border in its focused state. This would be confusing and disorienting for some users, especially in the HCM where the dark blue border loses color.  


[Screenshot of Fundamental Styles asset upload focus state](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Asset%20Upload%20Focus.png?csf=1&web=1&e=bfns5D)

[Screenshot of Fundamental Styles Semantic asset upload focus state in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Asset%20Upload%20Focus%20HCM.png?csf=1&web=1&e=xFT4gR)


### Images

**Visibility**

Images become completely invisible in HCM.


[Screenshot of Fundamental Styles images](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Image.png?csf=1&web=1&e=P3U3Ud)

[Screenshot of Fundamental Styles Semantic images in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Image%20HCM.png?csf=1&web=1&e=dN2iKd)


### Busy Indicator

**Visibility**

Though there are directions on how to use the busy indicator for contrast mode, none of the busy indicators are visible in HCM.


[Screenshot of Fundamental Styles busy indicator](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Busy%20Indicator%20Visibility.png?csf=1&web=1&e=bBNx38)

[Screenshot of Fundamental Styles busy indicator in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Busy%20Indicator%20Visibility%20HCM.png?csf=1&web=1&e=NBNuSo)

[Screenshot of Fundamental Styles busy indicator HCM usage example](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Busy%20Indicator%20Usage%20in%20High%20Contrast%20Mode.png?csf=1&web=1&e=UqtsQj)

[Screenshot of Fundamental Styles busy indicator HCM usage example in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Busy%20Indicator%20Usage%20in%20High%20Contrast%20Mode%20HCM.png?csf=1&web=1&e=y2x6y7)


### Calendar

**States, special days and modified days**

Due to the reduced color palette in the HCM, it is not possible to visually distinguish between the various states, special days, and modified days of the calendar grid. This qualifies as a loss of information.

_Date Modifiers_
[Screenshot of Fundamental Styles calendar elements modifiers](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Calendar%20grid%20elements%20modifiers.png?csf=1&web=1&e=BV2HnT)

[Screenshot of Fundamental Styles calendar elements modifiers in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Calendar%20grid%20elements%20modifiers%20HCM.png?csf=1&web=1&e=1fkvEv)

_Date States_

[Screenshot of Fundamental Styles calendar states](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Calendar%20elements%20state%20modifiers.png?csf=1&web=1&e=lowvUA)

[Screenshot of Fundamental Styles calendar states in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Calendar%20elements%20state%20modifiers%20HCM.png?csf=1&web=1&e=WxxMvC)

_Special Days_

[Screenshot of Fundamental Styles calendar special days](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Calendar%20special%20days.png?csf=1&web=1&e=DcKhP2)

[Screenshot of Fundamental Styles calendar special days in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Calendar%20special%20days%20HCM.png?csf=1&web=1&e=TpKi8z)

_Calendar Example_

[Screenshot of Fundamental Styles calendar example](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Calendar%20example.png?csf=1&web=1&e=gpVeMu)

[Screenshot of Fundamental Styles calendar example in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Calendar%20example%20HCM.png?csf=1&web=1&e=tmBmSW)

### Identifiers

**Outline**

Identifiers' outline not visible in HCM.


[Screenshot of Fundamental Styles Identifier](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Identifiers%20outline.png?csf=1&web=1&e=lMtLyf)

[Screenshot of Fundamental Styles Identifier in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Identifiers%20outline%20HCM.png?csf=1&web=1&e=VwM5Gy)

### List

**Standard List selected state**

Due to the reduced color palette in the HCM, it is not possible to visually distinguish between a selected and unselected list item because they rely solely on color. This qualifies as a loss of information.

[Screenshot of Fundamental Styles standard list selected item](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/List%20Selected.png?csf=1&web=1&e=X1NxXH)

[Screenshot of Fundamental Styles standard list selected item in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/List%20Selected%20HCM.png?csf=1&web=1&e=XesdtU)


**Borderless List selected state**

Due to the reduced color palette in the HCM, it is not possible to visually distinguish between a selected and unselected list item because they rely solely on color. The selected item has a bottom-border that visually looks like a list item separator. This qualifies as a loss of information and can be confusing for HCM users.

[Screenshot of Fundamental Styles Borderless List selected state](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/List%20Borderless.png?csf=1&web=1&e=1KE9B2)

[Screenshot of Fundamental Styles Borderless List selected state in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/List%20Borderless%20HCM.png?csf=1&web=1&e=VhU5Ys)


### Menu

**Active menu item**

Due to the reduced color palette in the HCM, it is not possible to visually distinguish between an active and inactive menu item because they rely solely on color. This qualifies as a loss of information.

[Screenshot of Fundamental Styles Active menu item](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Menu%20-%20Mobile%20Cozy%20Mode.png?csf=1&web=1&e=QLiBfY)

[Screenshot of Fundamental Styles Active menu item in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Menu%20-%20Mobile%20Cozy%20Mode%20HCM.png?csf=1&web=1&e=CtoS3s)


**Menu list with separated items**

Menu list item separator not visible in HCM. This qualifies as a loss of information.

[Screenshot of Fundamental Styles Menu list with separated items](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Menu%20list%20with%20separated%20items.png?csf=1&web=1&e=gZD32E)

[Screenshot of Fundamental Styles Active Menu list with separated items in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Menu%20list%20with%20separated%20items%20HCM.png?csf=1&web=1&e=OfYj6g)


**Menu list item states**

Due to the reduced color palette in the HCM, it is not possible to visually distinguish between the various states (regular vs hover vs active and selected vs selected-hover) of a menu list item. This qualifies as a loss of information.


[Screenshot of Fundamental Styles Menu list item states](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Menu%20List%20states.png?csf=1&web=1&e=XgSSwJ)

[Screenshot of Fundamental Styles Menu list item states in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Menu%20List%20states%20HCM.png?csf=1&web=1&e=B5Xtn5)

### Notification

**Outline**

Notification box outline not visible in HCM. This might be disorienting and confusing for some users as notification content will not be visually separated from the page content.

[Screenshot of Fundamental Styles notification](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Notification%20outline.png?csf=1&web=1&e=syEalf)

[Screenshot of Fundamental Styles notification in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Notification%20outline%20HCM.png?csf=1&web=1&e=ACf6D4)

### Popover

**Outline**

Popover body outline not visible in HCM. This might be disorienting and confusing for some users as popover contents will not be visually separated from the page content.

[Screenshot of Fundamental Styles popover](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Popover%20body%20outline.png?csf=1&web=1&e=Hx9tiD)

[Screenshot of Fundamental Styles popover in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Popover%20body%20outline%20HCM.png?csf=1&web=1&e=iIehSD)

### Select

**Option Selection State**

Due to the reduced color palette in the HCM, it is not possible to visually distinguish between a selected and unselected select option because they rely on color and bottom-border. The selected option has a bottom-border that visually looks like an item separator. This qualifies as a loss of information and can be confusing for HCM users.

[Screenshot of Fundamental Styles Select option selection state](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Select%20State.png?csf=1&web=1&e=XJ9gzm)

[Screenshot of Fundamental Styles Select option selection state in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Select%20State%20HCM.png?csf=1&web=1&e=ubwr9n)



### Sidenav

**Active Navigation Item State**

Due to the reduced color palette in the HCM, it is not possible to visually distinguish between active and inactive sidenav items because they rely on color and bottom-border. Active and inactive side nav items look alike. This qualifies as a loss of information and can be confusing for HCM users.

[Screenshot of Fundamental Styles Sidenav with Active Navigation Item](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Sidenav%20active%20item.png?csf=1&web=1&e=udaf6W)

[Screenshot of Fundamental Styles Select Sidenav with Active Navigation Item in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Sidenav%20active%20item%20HCM.png?csf=1&web=1&e=LTlYTF)


### Table

**Column header sorting indicator**

The column header sorting indicator is not visible in HCM. This qualifies as a loss of information.

[Screenshot of Fundamental Styles table with column sorting](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Table%20with%20sortable%20column%20headers.png?csf=1&web=1&e=ux9FHh)

[Screenshot of Fundamental Styles table with column sorting in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Table%20with%20sortable%20column%20headers%20HCM.png?csf=1&web=1&e=Z3aXRb)

### Token

**Default and Selected**

Due to the reduced color palette in the HCM, it is not possible to visually distinguish between the default and selected token types because they rely solely on color. This qualifies as a loss of information.

_Default Tokens_

[Screenshot of Fundamental Styles Default Tokens](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Token%20Default.png?csf=1&web=1&e=TsCJ5d)

[Screenshot of Fundamental Styles Default Tokens in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Token%20Default%20HCM.png?csf=1&web=1&e=yISluW)

_Selected Tokens_

[Screenshot of Fundamental Styles Selected Tokens](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Token%20state.png?csf=1&web=1&e=k2QNh3)

[Screenshot of Fundamental Styles Selected Tokens in windows high contrast mode](https://sap.sharepoint.com/:i:/r/sites/102791/ui-engineering/Shared%20Documents/CoreUI-UIA11y/Fundamental%20Style%20High%20Contrast%20audit/Token%20state%20HCM.png?csf=1&web=1&e=mI0Ig6)