## 0.25.0

### Feed List Item [#3857](https://github.com/SAP/fundamental-styles/pull/3857)

* Class `fd-feed-list__action` removed, use `fd-feed-list__actions` class instead.

**Before:**
```
<div class="fd-feed-list__action">
  ...
</div>
```

**After:**
```
<div class="fd-feed-list__actions">
  ...
</div>
```

### Form Grid [#3767](https://github.com/SAP/fundamental-styles/pull/3767)

* Class `fd-col__form-group` removed

**Before:**
```
<div class="fd-form-group fd-col__form-group fd-col">
    ...
</div>
```

**After:**
```
<div class="fd-form-group fd-col">
    ...
</div>
```

* Class `fd-form-group__item` removed

**Before:**
```html
<div class="fd-form-group">
    <div class="fd-form-group__item fd-form-item"> // <= Removed here
    </div>
</div>
```

**After:**
```html
<div class="fd-form-group">
    <div class="fd-form-item">
    </div>
</div>
```

* Class `fd-col--compact` removed, use `fd-form-item--compact` instead

**Before:**
```html
<div class="fd-container fd-form-layout-grid-container fd-form-group">
    <div class="fd-row fd-form-item">
        <div class="fd-col fd-col--compact"></div> // <= Removed here
    </div>
</div>
```

**After:**
```html
<div class="fd-container fd-form-layout-grid-container fd-form-group">
    <div class="fd-row fd-form-item fd-form-item--compact"> // <= Added here
        <div class="fd-col"></div>
    </div>
</div>
```

* Class `fd-row__form-item` removed

**Before:**
```html
<div class="fd-container fd-form-grid-layout-container fd-form-group">
    <div class="fd-form-item fd-row__form-item fd-row"></div> // <= Removed here
</div>
```

**After:**
```html
<div class="fd-container fd-form-grid-layout-container fd-form-group">
    <div class="fd-form-item fd-row"></div>
</div>
```

* Class `fd-row--top` removed

**Before:**
```html
<div class="fd-container fd-form-grid-layout-container">
    <div class="fd-row fd-row--top"> // <= Removed here
        <div class="fd-col fd-form-group">
            <div class="fd-row fd-form-item"></div>
        </div>
    </div>
</div>
```

**After:**
```html
<div class="fd-container fd-form-grid-layout-container">
    <div class="fd-row">
        <div class="fd-col fd-form-group">
            <div class="fd-row fd-form-item"></div>
        </div>
    </div>
</div>
```

* Classes applying approach of `fd-form-layout-grid` changed

**After:**
```html

// Single Form Group
<div class="fd-container fd-form-grid-layout-container fd-form-group"> // <= Form Group class applied to the container
    <div class="fd-row fd-form-item"> // <= Form Item class applied to row
        <div class="fd-col-6">
            <label></label>
        </div>
        <div class="fd-col-6">
            <input />
         </div>
    </div>
</div>

// Multiple Form Groups

<div class="fd-container fd-form-grid-layout-container">
    <div class="fd-row">
        <div class="fd-col fd-form-group"> // <= Form Group class applied to the column
            <div class="fd-row fd-form-item"> // <= Form Item class applied to row nested in the column
                <div class="fd-col-6">
                    <label></label>
                </div>
                <div class="fd-col-6">
                    <input />
                </div>
            </div>
        </div>
        <div class="fd-col fd-form-group">
            <div class="fd-row fd-form-item">
                <div class="fd-col-6">
                    <label></label>
                </div>
                <div class="fd-col-6">
                    <input />
                </div>
            </div>
        </div>
    </div>
</div>
```

## 0.24.0

### Breadcrumbs [#3512](https://github.com/SAP/fundamental-styles/pull/3512)
* Removed breadcrumbs link element. Use `fd-link` instead

**Before:**
```html
<li class="fd-breadcrumb__item"><a class="fd-breadcrumb__link" href="#">Men</a></li>
```

**After:**
```html
<li class="fd-breadcrumb__item"><a class="fd-link" href="#"><span class="fd-link__content">Men</span></a></li>
```

### Link [#3501](https://github.com/SAP/fundamental-styles/pull/3501) And [#3504](https://github.com/SAP/fundamental-styles/pull/3504)
* Link needs additional `span.fd-link__content` in the content now

**Before:**

```html
<a href="https://fundamental-styles.netlify.app" class="fd-link">Some anchor content</a>

<a href="https://fundamental-styles.netlify.app" class="fd-link">
    Some anchor content with icon
    <span class="sap-icon--slim-arrow-right sap-icon--s"></span>
</a>
```
**After:**

```html
<a href="https://fundamental-styles.netlify.app" class="fd-link"><span class="fd-link__content">Some anchor content</span></a>

<a href="https://fundamental-styles.netlify.app" class="fd-link">
    <span class="fd-link__content">Some anchor content with icon</span>
    <span class="sap-icon--slim-arrow-right sap-icon--s"></span>
</a>
```

### Carousel [#3439](https://github.com/SAP/fundamental-styles/pull/3439)

* Carousel content markup change, from now use element with class `fd-carousel__slides` for carousel items. 

**Before:**

```html
<div class="fd-carousel__content">
  <div class="fd-carousel__item fd-carousel__item--active">
    <img src="https://placehold.co/280x200">
  </div>
</div>
```

**After:**

```html
<div class="fd-carousel__content">
  <div class="fd-carousel__slides">
    <div class="fd-carousel__item fd-carousel__item--active">
      <img src="https://placehold.co/280x200">
    </div>
  </div>
</div>
```

### Grid List [#3429](https://github.com/SAP/fundamental-styles/pull/3430)

* Grid List Infobar markup change

**Before:**
```html
<div class="fd-toolbar fd-toolbar--info fd-toolbar--active fd-grid-list__filter" tabindex="0">
  Filtered by: Company (Company A, Company B)
  <span class="fd-toolbar__spacer"></span>
  <button class="fd-button fd-button--compact fd-button--transparent fd-grid-list__filter-button" aria-label="Cancel">
    <i class="sap-icon--decline"></i>
  </button>
</div>
```

**After:**
```html
<div class="fd-toolbar fd-toolbar--info fd-toolbar--active fd-grid-list__filter" tabindex="0">
  Filtered by: Company (Company A, Company B)
  <span class="fd-toolbar__spacer"></span>
  <i class="sap-icon--decline"></i>
</div>
```

### Progress Indicator [#3429](https://github.com/SAP/fundamental-styles/pull/3429)
* In case of semantic progress indicators, now `.fd-progress-indicator__icon` element should be added before label

**Before:**
```html
<div class="fd-progress-indicator fd-progress-indicator--negative">
  <div class="fd-progress-indicator__container">
    <div class="fd-progress-indicator__progress-bar" style="min-width: 10%; width: 10%;"></div>
      <div class="fd-progress-indicator__remaining">
        <span class="fd-progress-indicator__label">10%</span>
      </div>
    </div>
</div>
```

**After:**
```html
<div class="fd-progress-indicator fd-progress-indicator--negative">
  <div class="fd-progress-indicator__container">
    <div class="fd-progress-indicator__progress-bar" style="min-width: 10%; width: 10%;"></div>
      <div class="fd-progress-indicator__remaining">
        <span class="fd-progress-indicator__icon"></span>
        <span class="fd-progress-indicator__label">10%</span>
      </div>
    </div>
</div>
```

### Busy indicator [#3414](https://github.com/SAP/fundamental-styles/pull/3414)

* Busy indicator now always needs base `.fd-busy-indicator` class alongside `.fd-busy-indicator--(m|l)` size selectors.
* Contrast class renamed from `.contrast` to `.fd-busy-indicator--contrast`
* Circle classes renamed from `.fd-busy-indicator--circle-(0|1|2)` to `.fd-busy-indicator__circle`

**Before:**
```html
<div class="fd-busy-indicator--m contrast">
    <div class="fd-busy-indicator--circle-0"></div>
    <div class="fd-busy-indicator--circle-1"></div>
    <div class="fd-busy-indicator--circle-2"></div>
</div>
```

**After:**
```html
<div class="fd-busy-indicator fd-busy-indicator--m fd-busy-indicator--contrast">
    <div class="fd-busy-indicator__circle"></div>
    <div class="fd-busy-indicator__circle"></div>
    <div class="fd-busy-indicator__circle"></div>
</div>
```

### Shellbar [#3406](https://github.com/SAP/fundamental-styles/pull/3406)

* Shellbar actions should have `fd-button--transparent` class from now

**Before:**
```html
<div class="fd-shellbar__action fd-shellbar__action--desktop">
  <button class="fd-button fd-shellbar__button" aria-label="Notifications">
    <i class="sap-icon--bell"></i>
    <span class="fd-button__badge">251K</span>
  </button>
</div>
```

**After:**
```html
<div class="fd-shellbar__action fd-shellbar__action--desktop">
  <button class="fd-button fd-button--transparent fd-shellbar__button" aria-label="Notifications">
    <i class="sap-icon--bell"></i>
    <span class="fd-button__badge">251K</span>
  </button>
</div>
```

### User Menu search field [#3403](https://github.com/SAP/fundamental-styles/pull/3403)

The button from compact input group needs a compact modifier class.

**Before:**
```html
<div class="fd-input-group">
    <input class="fd-input fd-input--compact fd-input-group__input" type="text" id="aqwsde118" name="" aria-label="Search" placeholder="Search">
    <span class="fd-input-group__addon fd-input-group__addon--button fd-input-group__addon--compact">
        <button class="fd-input-group__button fd-button fd-button--icon fd-button--transparent" aria-label="Search">
            <i class="sap-icon--search"></i>
        </button>
    </span>
</div>
```

**After:**
```html
<div class="fd-input-group">
    <input class="fd-input fd-input--compact fd-input-group__input" type="text" id="aqwsde118" name="" aria-label="Search" placeholder="Search">
    <span class="fd-input-group__addon fd-input-group__addon--button fd-input-group__addon--compact">
        <button class="fd-input-group__button fd-button fd-button--icon fd-button--transparent fd-button--compact" aria-label="Search">
            <i class="sap-icon--search"></i>
        </button>
    </span>
</div>
```


### Tree [#3391](https://github.com/SAP/fundamental-styles/pull/3391)

* Action button now needs additional class `fd-tree__button`
* Higlight indicator tree containers previously were working only with modifier classes, without base class `has-highlight-indicator`, now they need base class

**Before:**
```html
<div class="fd-tree__item-container has-highlight-indicator--warning">
    <!-- Content -->
</div>
```

**After:**
```html
<div class="fd-tree__item-container has-highlight-indicator has-highlight-indicator--warning">
    <!-- Content -->
</div>
```

### Slider [#3381](https://github.com/SAP/fundamental-styles/pull/3381)

* Slider handle is now moved outside `fd-slider__track` element.

**Before:**
```html
<div class="fd-slider__inner">
            <div class="fd-slider__track">
                <div class="fd-slider__track-range" style="width: 50%;"></div>
                <div class="fd-slider__handle" tabindex="0" role="slider" aria-label="slider" aria-valuemin="1" aria-valuemax="100" aria-valuenow="50" style="left: 50%;"></div>
            </div>
        </div>
```

**After:**
```html
<div class="fd-slider__inner">
    <div class="fd-slider__handle" tabindex="0" role="slider" aria-label="slider" aria-valuemin="1" aria-valuemax="100" aria-valuenow="50" style="left: 50%;"></div>
    <div class="fd-slider__track">
        <div class="fd-slider__track-range" style="width: 50%;"></div>
    </div>
</div>
```
* Range slider now should have modifier class `fd-slider--range`

### Grid List [#3330](https://github.com/SAP/fundamental-styles/pull/3330)

* Styles file renamed, import changed.

_That matters only if you're importing scss files in you project._

**Before:**
```scss
@import '~fundamental-styles/dist/list-grid';
```

**After:**
```scss
@import '~fundamental-styles/dist/grid-list';
```

* Class `fd-grid-list__btn-navigation` changed to `fd-grid-list__item-navigation-indicator`, element shouldn't have button classes anymore.

**Before:**
```html
<button class="fd-button fd-button--compact fd-button--transparent fd-grid-list__btn-navigation" aria-label="Navigation">
    <i class="sap-icon--navigation-right-arrow"></i>
</button>
```

**After:**
```html
<span class="fd-grid-list__item-navigation-indicator" aria-label="Navigation">
    <i class="sap-icon--navigation-right-arrow"></i>
</span>
```

* Grid List Item Body markup changed.

**Before:**
```html
<div class="fd-grid-list__item-body">
    <div class="grid-list-item-body-example">
        <span class="fd-avatar fd-avatar--s grid-list-item-body-example-avatar" role="presentation"></span>
        <div>
            <h4 class="fd-title fd-title--h4">John Li</h4>
            <p>Product Owner, Company B</p>
            <div>
                <p>781 Main Street</p>
                <p>Anytown, SD 57401</p>
                <p>USA</p>
            </div>
            <a href="#" class="fd-link" tabindex="0">john_li@example.com</a>
        </div>
    </div>
</div>
```

**After:**
```html
<div class="fd-grid-list__item-body">
    <span class="fd-avatar fd-avatar--s fd-grid-list__item-image" role="presentation"></span>
    <div class="fd-grid-list__item-header">
        <h4 class="fd-title fd-title--h4 fd-grid-list__item-title">John Li</h4>
        <span class="fd-grid-list__item-subtitle">Product Owner, Company B</span>
    </div>
    <div class="fd-grid-list__item-content">
        <p>781 Main Street</p>
        <p>Anytown, SD 57401</p>
        <p>USA</p>
        <a href="#" class="fd-link" tabindex="0">john_li@example.com</a>
    </div>
</div>
```

### Icon Tabs Header [#3301](https://github.com/SAP/fundamental-styles/pull/3301)

* Overflow button instead of positioning itself using position: absolute, now positions using margin-left: auto. It now is always in the end of container

### Calendar [#3273](https://github.com/SAP/fundamental-styles/pull/3273), [3357](https://github.com/SAP/fundamental-styles/pull/3357)

* Year & month items, not the day items, should have button inside with `fd-button fd-button--transparent fd-calendar__item-button` classes.

**Before:**
```html
<td role="gridcell" class="fd-calendar__item">
    <span class="fd-calendar__text" role="button">2076 - 2086</span>
</td>
```

**After:**
```html
<td role="gridcell" class="fd-calendar__item">
    <button class="fd-button fd-button--transparent fd-calendar__item-button">
        <span class="fd-calendar__text" role="button">2076 - 2086</span>
    </button>
</td>
```

### Table [#3299](https://github.com/SAP/fundamental-styles/pull/3299)

* Now you should wrap text in element with `fd-table__text` class to apply text shadow to it.

**Before:**
```html
<!-- Shadow applied on the __cell level -->
<td class="fd-table__cell">
    Text
</td>
```

**After:**
```html
<td class="fd-table__cell">
    <!-- Shadow applied on the __text level -->
    <span class="fd-table__text">Text</span>
</td>
```

### Toolbar [#3269](https://github.com/SAP/fundamental-styles/pull/3269)

* updated the markup for the title element in the Toolbar with Title
* added a new class for Title used in Toolbar: `fd-toolbar__title`

**Before:**

```html
<h4>Producs (104)</h4>
```

**After:**

```html
<h4 class="fd-title fd-title--h4 fd-toolbar__title">Products (104)</h4>
```

### Shellbar [#3254](https://github.com/SAP/fundamental-styles/pull/3254)
* `.fd-shellbar__counter--overflowed`, `.fd-shellbar__counter--notification` classes removed. Use `fd-button__badge` insted.

**Before:**
```html
<button class="fd-button fd-shellbar__button">
  <i class="sap-icon--bell"></i>

  <span class="fd-counter fd-counter--notification fd-shellbar__counter--notification fd-shellbar__counter--overflowed">251234</span>
</button>
```
**Now:**
```html
<button class="fd-button fd-shellbar__button">
  <i class="sap-icon--overflow"></i>
  <span class="fd-button__badge">251K</span>
</button>
```

* Elements classes change to conform BEM metodology.
    * `.fd-shellbar__input-group__input` => `.fd-shellbar__input-group-input`.
    * `.fd-shellbar__input-group__addon` => `.fd-shellbar__input-group-addon`.

**Before:**
```html
<div class="fd-input-group fd-shellbar__input-group">
  <input type="text" class="fd-input fd-input-group__input fd-shellbar__input-group__input">
  <span class="fd-input-group__addon fd-shellbar__input-group__addon fd-input-group__addon--button">
    <button aria-label="navigation-down-arrow-button" class="fd-shellbar__button fd-button">
      <i class="sap-icon--navigation-down-arrow"></i>
    </button>
  </span>
</div>
```

**After:**
```html
<div class="fd-input-group fd-shellbar__input-group">
  <input type="text" class="fd-input fd-input-group__input fd-shellbar__input-group-input">
  <span class="fd-input-group__addon fd-shellbar__input-group-addon fd-input-group__addon--button">
    <button aria-label="navigation-down-arrow-button" class="fd-shellbar__button fd-button">
      <i class="sap-icon--decline"></i>
    </button>
  </span>
</div>
```

* Elements classes removed due to not being used.
    * `.fd-shellbar__button--icon`.
    * `.fd-shellbar__side-nav-control`

### Message Box [#3257](https://github.com/SAP/fundamental-styles/pull/3257)
* changed the names of the icons used in semantic Message Box.
* Before: sap-icon--question-mark, sap-icon--message-error, sap-icon--message-success, sap-icon--message-warning, sap-icon--message-information
* Now: sap-icon--sys-help-2, sap-icon--error, sap-icon--sys-enter-2, sap-icon--alert, sap-icon--information

## 0.23.0

### Theming [#3231](https://github.com/SAP/fundamental-styles/pull/3231)

Previously theme variables were included in bundles and CSS files were distributed with theme name postfix. Without postfix CSS file was targetting
default `sap_fiori_3` theme. Since IE11 support it dropped, there is no fallbacks in our builds and because of that theming variables are not directly
included inside builds

**Before:**

```html
<link href='~fundamental-styles/dist/fundamental-styles-{themeName}.css' rel='stylesheet'>
```
**After:**

```html
<link href='~@sap-theming/theming-base-content/content/Base/baseLib/{themeName}/css_variables.css' rel='stylesheet'>
<link href='~fundamental-styles/dist/theming/{themeName}.css' rel='stylesheet'>
<link href='~fundamental-styles/dist/fundamental-styles.css' rel='stylesheet'>
```


## 0.22.0

### Upload collection [#3227](https://github.com/SAP/fundamental-styles/pull/3227)
* Upload collection item object status layout changed & now needs additional classes to be applied

**Before:**
```html
<div class="fd-upload-collection__status-group">
  <span class="fd-object-status fd-object-status--negative">
    This is a negative status
  </span>
</div>
```

**After:**
```html
<div class="fd-upload-collection__status-group">
  <span class="fd-object-status fd-upload-collection__status-group-item fd-object-status--negative">
    <span class="fd-object-status__text fd-upload-collection__status-group-item-text">This is a negative status</span>
  </span>
</div>
```

### Fixed Card Layout [#3208](https://github.com/SAP/fundamental-styles/pull/3208)
Updated component layout.

* No more columns.
* Additional `fd-fixed-card-layout__card-layout--columns-N` class for the container element introduced. Where `1 < N < 10`.
* `height` or `max-height` now required for the container element.

**Before:**
```html
<div class="fd-fixed-card-layout__card-layout">
  <div class="fd-fixed-card-layout__column">
    <div class="fx-fixed-card-layout__card">
    </div>

    <div class="fx-fixed-card-layout__card">
    </div>
  </div>
<div>
```

**After:**
```html
<div class="fd-fixed-card-layout__card-layout fd-fixed-card-layout__card-layout--columns-3" style="height: 1000px">
  <div class="fx-fixed-card-layout__card">
  </div>

  <div class="fx-fixed-card-layout__card">
  </div>
<div>
```

### Avatar [#3172](https://github.com/SAP/fundamental-styles/pull/3172)
Updated Avatar types

**Before:**

- Types: indigo, cyan, pink, teal, crimson, yellow, lime

**After:**

- _No change:_ indigo, cyan, pink, teal

- _Changed_: crimson is now raspberry, yellow is now mango, lime is no longer supported

- _New types:_ red, blue, green, grey


### Info Label [#3172](https://github.com/SAP/fundamental-styles/pull/3172)
Updated Info Label types

**Before:**

- Types: yellow, crimson, lime, indigo, grey, cyan, pink, teal


**After:**

- _No change:_ indigo, cyan, pink, teal

- _Changed:_ crimson is now raspberry, yellow is now mango, lime is no longer supported

- _New types:_ red, blue, green, display

### Fiori Next Notifications [#3194](https://github.com/SAP/fundamental-styles/pull/3194)
- use icon instead of object status in the semantic container

**Before:**
```html
<div class="fn-notification__semantic-container">
    <div class="fn-object-status fn-object-status--positive">
      <span class="sap-icon sap-icon--status-positive"></span>
    </div>
    <span class="fn-notification__semantic-title">Positive</span>
</div>
```

**After:**
```html
<div class="fn-notification__semantic-container">
    <span class="sap-icon sap-icon--status-positive"></span>
    <span class="fn-notification__semantic-title">Positive</span>
</div>
```
- use nested button instead of layout button for close


**Before:**
```html
<button class="fn-button fn-button--layout fn-button--icon-only" aria-label="More">
      <span class="sap-icon sap-icon--decline"></span>
</button>
```

**After:**
```html
<button class="fn-nested-button" aria-label="nested button">
    <span class="sap-icon sap-icon--decline"></span>
</button>
```


### Fiori Next Message Strip [#3192](https://github.com/SAP/fundamental-styles/pull/3192)
- added a new modifier class `.fn-message-strip--dismissible` for when the message strip is dismissible (has a close button)
- use Nested instead of Layout for the close button of the Message strip
  **Before:**
```html
<div class="fn-message-strip">
  <span class="fn-message-strip__text">Information (default) Message Strip Text</span>
  <button class="fn-button fn-button--layout fn-button--icon-only fn-message-strip__close-button" aria-label="Close">
    <span class="sap-icon sap-icon--decline"></span>
  </button>
</div>
```

**After:**
```html
<div class="fn-message-strip fn-message-strip--dismissible">
    <span class="fn-message-strip__text">Information (default) Message Strip Text</span>
    <button class="fn-nested-button fn-message-strip__close-button" aria-label="close">
        <span class="sap-icon sap-icon--decline"></span>
    </button>
</div>
```

### Fiori Next Card [#3177](https://github.com/SAP/fundamental-styles/pull/3177)

**Before:**
```html
<div class="fn-card">
  <div class="fn-card__title-icon-button-container">
    <div class="fn-avatar fn-avatar--xs fn-avatar--circle fn-card__title-icon">...</div>
    <div class="fn-card__title-container">
      <h1 class="fn-card__title">...</h1>
      <span class="fn-card__subtitle">...</span>
    </div>
    <button class="fn-button fn-button--secondary fn-card__title-button">...</button>
  </div>
</div>
```

**After:**
```html
<div class="fn-card">
   <div class="fn-card__header">
       <span class="fn-icon fn-icon--sys-help-2">...</span>
       <div class="fn-card__title-container">
          <h1 class="fn-card__title">...</h1>
          <p class="fn-card__subtitle">...</p>
       </div>
       <div class="fn-card__actions-container">...</div>
   </div>
   <div class="fn-card__content">...</div>
</div>
```

## 0.21.0
### Pagination [#3067](https://github.com/SAP/fundamental-styles/pull/3067)
- More element now supports cozy & compact modes. To show more element in compact mode `fd-pagination__more--compact` class required.

**Before**
```html
<span class='fd-pagination__more' role='presentation'></span>
```

**After**
```html
<span class='fd-pagination__more fd-pagination__more--compact' role='presentation'></span>
```

### Pagination [#2973](https://github.com/SAP/fundamental-styles/pull/2973)
- If > 9 pages then 9 elements should be shown - including page links, more, current page input. Otherwise, all pages should be shown, use the link instead of input with `.is-active` class or `aria-selected="true"` attribute for the current page. Input should still be present to be shown in the mobile mode, but it's hidden in desktop mode if < 9 pages.

- Add an additional label with class `.fd-pagination__label` after the input in the mobile mode with the number of pages available.

**Before**
```html
<label class='fd-form-label fd-pagination__label' for='cozyPageInput'>Page:</label>

<input id='cozyPageInput' class='fd-input fd-pagination__input' type='number' min='1' max='500' value='500' required />
```

**After**
```html
<label class='fd-form-label fd-pagination__label' for='cozyPageInput'>Page:</label>

<input id='cozyPageInput' class='fd-input fd-pagination__input' type='number' min='1' max='500' value='500' required />

<label class='fd-form-label fd-pagination__label' for='lastPageInput'>of 500</label>
```


### (fn) Tabs [#3012](https://github.com/SAP/fundamental-styles/pull/3012)

- removed classes: `.fn-tabs--individual`, `.fn-tabs--line`
- added new classes: `.fn-tabs--positive`, `.fn-tabs--critical`, `.fn-tabs--negative`, `.fn-tabs--multi-instance`, `.fn-tabs__icon`, `.fn-tabs__text`, `.fn-tabs__button`

Before:
```html
<ul class="fn-tabs" role="tablist">
    <li role="tab" tabindex="0" class="fn-tabs__item fn-tabs__item--selected">One</li>
    <li role="tab" tabindex="0" class="fn-tabs__item">Two</li>
  </ul>
```

After:
```html
<ul class="fn-tabs" role="tablist">
        <li role="tab" tabindex="0" class="fn-tabs__item fn-tabs__item--selected">
            <div class="fn-tabs__icon">
                <span class="sap-icon sap-icon--calendar"></span>
            </div>
            <div class="fn-tabs__text">Tab Item</div>
            <button class="fn-nested-button fn-tabs__button" aria-label="show children elements" tabindex="-1">
                <span class="sap-icon sap-icon--megamenu"></span>
            </button>
        </li>
        <li role="tab" tabindex="0" class="fn-tabs__item">
            <div class="fn-tabs__icon">
                <span class="sap-icon sap-icon--calendar"></span>
            </div>
            <div class="fn-tabs__text">Tab Item</div>
        </li>
</ul>
```

### (fn) Inputs: text field, select, search [#2960](https://github.com/SAP/fundamental-styles/pull/2960)
BREAKING CHANGE:
- Select: removed all `.fn-select` classes: `.fn-select`, `.fn-select__menu`, `.fn-select__item`, `.fn-select__input`

**Before:**
```html
<div class="fn-select">
    <div class="fn-text-field">
      <label class="fn-text-field__label" for="field-1">Standard Selector</label>
      <div class="fn-text-field__input-container">
        <input class="fn-text-field__input fn-select__input" type="text" id="field-1" placeholder="Select an option" readonly />
        <div class="fn-text-field__input-border"></div>
        <span class="sap-icon sap-icon--navigation-down-arrow"></span>
      </div>
    </div>
    <ul class="fn-select__menu" role="listbox" aria-label="Select menu">
      <li class="fn-select__item" role="option" tabindex="0">Option</li>
      <li class="fn-select__item fn-select__item--selected" role="option" tabindex="0">Selected</li>
      <li class="fn-select__item" role="option" tabindex="0">Option</li>
      <li class="fn-select__item" role="option" tabindex="0">Option</li>
    </ul>
</div>
```

**After:**
```html
<div class="fn-input fn-input--select" tabindex="0">
    <input class="fn-input__text-field" type="text" id="field-1" placeholder="Placeholder" tabindex="-1" />
    <div class="fn-input__border"></div>
    <button class="fn-nested-button" aria-label="nested button" tabindex="-1">
      <span class="sap-icon sap-icon--megamenu"></span>
    </button>
</div>
```

- Search: removed `.fn-search__icon`, `.fn-search__button`, `.fn-search__clear`

**Before:**
```html
<div class="fn-search">
    <span class="sap-icon sap-icon--search fn-search__icon"></span>
    <input type="search" class="fn-search__input" placeholder="Search everything" />
    <button class="fn-search__button" aria-label="navigation right arrow button">
      <span class="sap-icon sap-icon--navigation-right-arrow"></span>
    </button>
    <button class="fn-search__clear" aria-label="clear button">
      <span class="sap-icon sap-icon--decline"></span>
    </button>
</div>
```

**After:**
```html
<div class="fn-search">
    <span class="sap-icon sap-icon--search"></span>
    <input type="search" class="fn-search__input" placeholder="Search everything" />
    <span class="sap-icon sap-icon--navigation-right-arrow"></span>
</div>
```

- Text Field: removed all `.fn-text-field` classes: `.fn-text-field`, `.fn-text-field__label`, `.fn-text-field__input-container`, `.fn-text-field__input`, `.fn-text-field__input-border`

**Before:**
```html
<div class="fn-text-field">
    <label class="fn-text-field__label" for="field-1">Label</label>
    <div class="fn-text-field__input-container">
      <input class="fn-text-field__input" type="text" id="field-1" placeholder="Placeholder" />
      <div class="fn-text-field__input-border"></div>
    </div>
</div>
```

**After:**
```html
<div class="fn-input">
    <input class="fn-input__text-field" type="text" id="field-1" placeholder="Placeholder" />
    <div class="fn-input__border"></div>
</div>
```

### (fn) Radio and Checkbox [#2948](https://github.com/SAP/fundamental-styles/pull/2948)
- `.fn-checkbox--group` deleted
- `.fn-fieldset`, `fn-fieldset--full-width` and `fn-fieldset--horizontal` new classes

Before:
```html
<div style="width: 10rem">
    <label class="fn-checkbox fn-checkbox--group" tabindex="0">
      <input class="fn-checkbox__input" type="checkbox" checked="checked" tabindex="-1">
      <span class="fn-checkbox__checkmark"></span>
      <span class="fn-checkbox__label">First</span>
    </label>
    <label class="fn-checkbox fn-checkbox--group" tabindex="0">
      <input class="fn-checkbox__input" type="checkbox" tabindex="-1">
      <span class="fn-checkbox__checkmark"></span>
      <span class="fn-checkbox__label">Second</span>
    </label>
</div>
```

After:
```html
<fieldset class="fn-fieldset">
    <label class="fn-checkbox" tabindex="0">
      <input class="fn-checkbox__input" type="checkbox" name="checkbox_group" tabindex="-1" aria-label="checkbox" checked="checked">
      <span class="fn-checkbox__checkmark"></span>
      <span class="fn-checkbox__label">First</span>
    </label>
    <label class="fn-checkbox" tabindex="0">
      <input class="fn-checkbox__input" type="checkbox" name="checkbox_group" tabindex="-1" aria-label="checkbox">
      <span class="fn-checkbox__checkmark"></span>
      <span class="fn-checkbox__label">Second</span>
    </label>
</fieldset>
```

### (fn) Button classes [#2932](https://github.com/SAP/fundamental-styles/pull/2932)
updated modifier classes to follow the naming in the design

Before:
* secondary | `fn-button--secondary`
* flat | `fn-button--flat`
* outline | `fn-button--outline`
* naked | `fn-button--naked`
* link | `fn-button--link`

After:
* emphasized (primary) | `fn-button--emphasized`
* ghost (secondary) | `fn-button--ghost`
* neutral (secondary) | `fn-button--neutral`
* transparent (layout) | `fn-button--transparent`
* accept (semantic) | `fn-button--accept`
* success (semantic) | `fn-button--success`
* attention (semantic) | `fn-button--attention`
* critical (semantic) | `fn-button--critical`
* reject (semantic) | `fn-button--reject`
* negative (semantic) | `fn-button--negative`
* toggled (semantic) | `fn-button--toggled`

### Pagination [#2912](https://github.com/SAP/fundamental-styles/pull/2912)

The layout of the component has totally changed. Mobile mode implemented. Please rework your pagination components accordingly to the new layout and see docs for more examples.


Before:
```html
<div class="fd-pagination">
  <span class="fd-pagination__total">500 items</span>
  <nav class="fd-pagination__nav">
    <a href="#" class="fd-pagination__link fd-pagination__link--previous" aria-label="Previous" aria-disabled="false"></a>
    <a href="#" class="fd-pagination__link">1</a>
    <span class="fd-pagination__more" role="presentation"></span>
    <a href="#" class="fd-pagination__link">21</a>
    <a href="#" class="fd-pagination__link is-selected">22</a>
    <a href="#" class="fd-pagination__link">23</a>
    <span class="fd-pagination__more" role="presentation"></span>
    <a href="#" class="fd-pagination__link">50</a>
    <a href="#" class="fd-pagination__link fd-pagination__link--next" aria-label="Next" aria-disabled="false"></a>
  </nav>
</div>
```

Now:
```html
<div class="fd-pagination">
  <!-- Optional -->
  <div class="fd-pagination__per-page">
    <label class="fd-form-label fd-pagination__per-page-label" id="resultsPerPageSelect">Results per page: </label>

    <!-- Results per page select goes here -->
  </div>

  <nav class="fd-pagination__nav">
    <a href="#"
      class="fd-button fd-button--transparent fd-pagination__button fd-pagination__button--mobile"
      aria-label="First" aria-disabled="false">
      <i class="sap-icon sap-icon--media-rewind"></i>
    </a>

    <a href="#" class="fd-button fd-button--transparent fd-pagination__button" aria-label="Previous"
      aria-disabled="false">
      <i class="sap-icon sap-icon--navigation-left-arrow"></i>
    </a>

    <a href="#" class="fd-button fd-button--transparent fd-pagination__link">1</a>

    <span class="fd-pagination__more" role="presentation"></span>

    <a href="#" class="fd-button fd-button--transparent fd-pagination__link">499</a>

    <label class="fd-form-label fd-pagination__label" for="perPageInput">Page:</label>

    <input id="perPageInput" class="fd-input fd-pagination__input" type="number" min="1" max="500"
      value="500" required />

    <a href="#" class="fd-button fd-button--transparent fd-pagination__button" aria-label="Next"
      aria-disabled="true">
      <i class="sap-icon sap-icon--navigation-right-arrow"></i>
    </a>

    <a href="#"
      class="fd-button fd-button--transparent fd-pagination__button fd-pagination__button--mobile"
      aria-label="Last" aria-disabled="true">
      <i class="sap-icon sap-icon--media-forward"></i>
    </a>
  </nav>

  <div class="fd-pagination__total">
    <span class="fd-form-label fd-pagination__total-label">500 Results</span>
  </div>
</div>
```
### Checkbox [#2905](https://github.com/SAP/fundamental-styles/pull/2905)
- **Checkbox:** introduced a new element with a class `.fd-checkbox__label-container` that is necessary for the fake focus and the new way of implementing the tri-state.

Before:
```html
<label class="fd-checkbox__label">
    <span class="fd-checkbox__text">Apple</span>
</label>
```

Now:
```html
<label class="fd-checkbox__label">
    <div class="fd-checkbox__label-container">
        <span class="fd-checkbox__text">Apple</span>
    </div>
</label>
```

- **Checkbox:** introduced a new modifier class for the label `.fd-checkbox__label--required` for when the Checkbox is a required element. It replaces the `.fd-from-label--required` modifier class.

Before:
```html
<input type="checkbox" class="fd-checkbox">
<label class="fd-checkbox__label fd-form-label--required">
    <span class="fd-checkbox__text">Required Checkbox</span>
</label>
```

Now:
```html
<input type="checkbox" class="fd-checkbox">
<label class="fd-checkbox__label fd-checkbox__label--required">
    <span class="fd-checkbox__text">Required Checkbox</span>
</label>
```

### Added modifier classes for Dialog [#2877](https://github.com/SAP/fundamental-styles/pull/2877)
- Added new modifier `.fd-dialog--no-backdrop` that is needed, if dialog is used without overlay. Centers the dialog vertically and horizontally

Before:
```html
<section class="fd-dialog">
  ...
```

After:
```html
<section class="fd-dialog fd-dialog--no-backdrop">
  ...
```

- Added new modifier `.fd-dialog--targeted`, that should be used, if dialog is attached to the specific element, not body

Before:
```html
<section class="fd-dialog">
  ...
```

After:
```html
<section class="fd-dialog fd-dialog--targeted">
  ...
```

### removed files:
- `variables.css`, `variables-sap_fiori_3_dark.css`, `variables-sap_fiori_3.css`, `variables-sap_fiori_3_light.css`, `variables-sap_fiori_3_hcb.css`, `variables-sap_fiori_3_hcw.css`

### Added modifier class for Icon Tab Bar [#2864](https://github.com/SAP/fundamental-styles/pull/2864)
- Added new modifier `.fd-icon-tab-bar__item--dnd-separator-end` to be able to put separator after the tab element

Before:
```html
<li role="presentation" class="fd-icon-tab-bar__item fd-icon-tab-bar__item--dnd-separator">
    <a role="tab" class="fd-icon-tab-bar__tab" href="#section1-1" id="tab1-1">
        <span class="fd-icon-tab-bar__tag">Insert After Item</span>
    </a>
</li>
  ...
```

After:
```html
<li role="presentation" class="fd-icon-tab-bar__item fd-icon-tab-bar__item--dnd-separator-end">
    <a role="tab" class="fd-icon-tab-bar__tab" href="#section1-1" id="tab1-1">
        <span class="fd-icon-tab-bar__tag">Insert After Item</span>
    </a>
</li>
  ...
```

- Removed additional modifier `.fd-icon-tab-bar__item--dnd-separator-vertical`, that was necessary for nested tabs. Now it's not needed

Before:
```html
<li tabindex="-1" role="listitem" aria-level="1" class="fd-list__item fd-list__item--link fd-icon-tab-bar__list-item fd-icon-tab-bar__item--dnd-separator fd-icon-tab-bar__item--dnd-separator-vertical">
    <a tabindex="0" class="fd-list__link fd-icon-tab-bar__list-link">
        <span class="fd-list__title">Insert Before Subsection</span>
    </a>
</li>
  ...
```

After:
```html
<li tabindex="-1" role="listitem" aria-level="1" class="fd-list__item fd-list__item--link fd-icon-tab-bar__list-item fd-icon-tab-bar__item--dnd-separator">
    <a tabindex="0" class="fd-list__link fd-icon-tab-bar__list-link">
        <span class="fd-list__title">Insert Before Subsection</span>
    </a>
</li>
  ...
```
## 0.20.0

#### Horizontal and Shell Navigation [#2701](https://github.com/SAP/fundamental-styles/pull/2701)

- introduced a wrapper element for Tool Header and Navigation IconTabBar:

Before:
```html
<div class="fd-tool-header">...</div>
<div class="fd-icon-tab-bar fd-icon-tab-bar--navigation fd-icon-tab-bar--sm">...</div>
```

Now:
```html
<div class="fd-horizontal-navigation">
    <div class="fd-tool-header">...</div>
    <div class="fd-icon-tab-bar fd-icon-tab-bar--navigation fd-icon-tab-bar--navigation-horizontal fd-icon-tab-bar--sm">...</div>
</div>
```

- introduced an additional modifier class `.fd-icon-tab-bar--navigation-horizontal` to IconTabBar when used in Horizontal Navigation:

Before:
```html
<div class="fd-icon-tab-bar fd-icon-tab-bar--navigation fd-icon-tab-bar--sm">...</div>
```

Now:
```html
<div class="fd-icon-tab-bar fd-icon-tab-bar--navigation fd-icon-tab-bar--navigation-horizontal fd-icon-tab-bar--sm">...</div>
```


#### Added modifier class for Nested list popover [#2621](https://github.com/SAP/fundamental-styles/pull/2621)

- Added new modifier `.fd-nested-list--popover` to display nested list inside a popover.

Before:
```html
<ul class="fd-nested-list">
  ...
```

After:
```html
<ul class="fd-nested-list fd-nested-list--popover">
  ...
```

#### Added missing styles for icon tab bar [#2634](https://github.com/SAP/fundamental-styles/pull/2634)

- Added new modifier `.fd-icon-tab-bar__header--left-offset` when left overflow button are shown
  Before:
```html
<ul class="fd-icon-tab-bar__header">
  ...
```

After:
```html
<ul class="fd-icon-tab-bar__header fd-icon-tab-bar__header--left-offset">
  ...
```

- Added new modifieres with semantic colors for list items inside popover `.fd-icon-tab-bar__list-item--informative`, `.fd-icon-tab-bar__list-item--positive`, `.fd-icon-tab-bar__list-item--negative`, `.fd-icon-tab-bar__list-item--critical`
  Before:
```html
<li class="fd-icon-tab-bar__list-item">
  ...
```

After:
```html
<li class="fd-icon-tab-bar__list-item fd-icon-tab-bar__list-item--informative">

...
```

- Added new html structure for list of icon type items
```html
<span class="fd-icon-tab-bar__list-item-icon-container">
  <span class="fd-list__icon fd-icon-tab-bar__list-item-icon">
    <i class="sap-icon--letter"></i>
  </span>
</span>
```


#### Rating Indicator [#2600](https://github.com/SAP/fundamental-styles/pull/2614)

- Display mode modifier class change from `is-display-mode` to `fd-rating-indicator--display-mode`.

Before:
```html
<div class="fd-rating-indicator is-display-mode">
  ...
```

After:
```html
<div class="fd-rating-indicator fd-rating-indicator--display-mode">
  ...
```

#### Icon Tab Bar [#2600](https://github.com/SAP/fundamental-styles/pull/2600)
- Added an additional modifier class `fd-icon-tab-bar__item--overflow` to `fd-icon-tab-bar__item` for the `li` element wrapping the overflow button

Before:
```html
<li role="presentation" class="fd-icon-tab-bar__item">
  <button class="fd-icon-tab-bar__overflow">.....</button>
</li>
```
After:
```html
 <li role="presentation" class="fd-icon-tab-bar__item fd-icon-tab-bar__item--overflow">
  <button class="fd-icon-tab-bar__overflow">.....</button>
</li>
```

- Added an additional modifier class `fd-icon-tab-bar__popover-body` to `fd-popover__body` for the overflow

Before:
```html
<div class="fd-popover__body fd-popover__body--no-arrow fd-popover__body--right" aria-hidden="false">...</div>
```
After:
```html
<div class="fd-popover__body fd-popover__body--no-arrow fd-popover__body--right fd-icon-tab-bar__popover-body" aria-hidden="false">...</div>
```

## 0.19.0

#### Toolbar [#2589](https://github.com/SAP/fundamental-styles/pull/2589)
- Modified class name as per BEM naming convention `fd-toolbar__overflow`

Before:
```html
<div class="fd-toolbar__overflow__body">
```

After:
```html
 <div class="fd-toolbar__overflow">
```

- Added modifiers for overflow body elements `fd-toolbar__button`, `fd-toolbar__button--menu`

Before:
```html
<button class="fd-button fd-button--compact fd-button--transparent">Edit</button>
```

After:
```html
<button class="fd-button fd-button--compact fd-button--transparent fd-toolbar__overflow-button">Edit</button>
<button class="fd-button fd-button--compact fd-button--transparent fd-button--menu fd-toolbar__overflow-button fd-toolbar__overflow-button--menu">
     <span class="fd-button__text">Menu Button</span>
     <i class="sap-icon--slim-arrow-down"></i>
</button>
```

- Changed `fd-toolbar__overflow__label` class name to `fd-toolbar__overflow-label`

Before:
```html
<label class="fd-label fd-toolbar__overflow__label">Label</label>
```

After:
```html
 <label class="fd-label fd-toolbar__overflow-label">Label</label>
```

- Changed `fd-toolbar__overflow__form__label` class name to `fd-toolbar__overflow-form-label` with modifier class  `fd-toolbar__overflow-form-label--text`

Before:
```html
<label class="fd-form-label fd-toolbar__overflow__form__label">Form label</label>
```

After:
```html
<label class="fd-form-label fd-toolbar__overflow-form-label fd-toolbar__overflow-form-label--text">Form label</label>
```

#### Grid list [#2525](https://github.com/SAP/fundamental-styles/pull/2525)
- Added a modifier class `fd-grid-list__btn-navigation` to the navigation button to support RTL.

Before:
```html
<button class="fd-button fd-button--compact fd-button--transparent" aria-label="Navigation">
    <i class="sap-icon--navigation-right-arrow"></i>
</button>
```

After:
```html
<button class="fd-button fd-button--compact fd-button--transparent fd-grid-list__btn-navigation" aria-label="Navigation">
    <i class="sap-icon--navigation-right-arrow"></i>
</button>
```

#### Table [#2549](https://github.com/SAP/fundamental-styles/pull/2549)

- From now adding modifier classes `fd-table__checkbox` and `fd-table__checkbox-label` to the checkboxes inside the table is required to have appropriate styles.

Before:
```html
  <td class="fd-table__cell fd-table__cell--checkbox">
    <input aria-label="checkbox" type="checkbox" class="fd-checkbox fd-checkbox--compact" id="Ai4HF611">
    <label class="fd-checkbox__label" for="Ai4HF611"></label>
  </td>
```

After:
```html
  <td class="fd-table__cell fd-table__cell--checkbox">
    <input aria-label="checkbox" type="checkbox" class="fd-checkbox fd-checkbox--compact fd-table__checkbox" id="Ai4HF611">
    <label class="fd-checkbox__label fd-table__checkbox-label" for="Ai4HF611"></label>
  </td>
```

#### Slider [#2504](https://github.com/SAP/fundamental-styles/pull/2504)

- Added modifier class `fd-slider--lg` to slider component to prevent the slider-handle from getting out of the slider container.

Before:
```html
  <div class="fd-slider">
```
After:
```html
  <div class="fd-slider fd-slider--lg">
```
#### Bar [#2480](https://github.com/SAP/fundamental-styles/pull/2480)

- Added modifier class `fd-bar__element--title` class to bar component when title is placed as first element to add 0.5rem padding to it as per visual core.

Before:
```html
<div class="fd-bar__element">  
<h6 class="fd-title fd-title--h6" aria-label="text">TEXT</h6>
</div>
```
After:
```html
<div class="fd-bar__element fd-bar__element--title">
<h6 class="fd-title fd-title--h6" aria-label="text">TEXT</h6>
</div>
```


#### Form Grid [#2371](https://github.com/SAP/fundamental-styles/pull/2371)

- Added a new modifier class to fd-row to achieve even alignment of its elements:`fd-row--top` in a form.

Before:
```html
<div class="fd-row">
```
After:
```html
<div class="fd-row fd-row--top">
```

#### Table [#2384](https://github.com/SAP/fundamental-styles/pull/2384)

- To have special border after last fixed (freeze) column applying `fd-table__cell--fixed-last` class is required.

Before:

```html
<th class="fd-table__cell fd-table__cell--fixed" scope="row">Row header</th>
```

After:

```html
<th class="fd-table__cell fd-table__cell--fixed fd-table__cell--fixed-last" scope="row">Row header</th>
```

#### Status Indicator [#2367](https://github.com/SAP/fundamental-styles/pull/2367)

- fixed extra margin on the status indicator label.

Before:

```html
<span class="fd-status-indicator__label fd-status-indicator__label--lg">100%</span>
```

After:

```html
<span class="fd-status-indicator__label fd-status-indicator__label--lg fd-status-indicator__label--right">100%</span>
```

#### Radio Buttons [#2332](https://github.com/SAP/fundamental-styles/pull/2332)

- fixed VoiceOver broken outline for radio buttons

Before:

```html
<div class="fd-form-item">
    <input type="radio" class="fd-radio" id="pDidh761" name="radio1" checked>
    <label class="fd-radio__label" for="pDidh761">
        Field label
    </label>
</div>
```

After:

```html
<div class="fd-form-item">
    <div class="fd-radio__wrapper">
        <input type="radio" class="fd-radio" id="pDidh761" name="radio1" checked>
        <label class="fd-radio__label" for="pDidh761">
            Field label
        </label>
    </div>
</div>
```

## 0.18.0

#### Notifications [#2272](https://github.com/SAP/fundamental-styles/pull/2272)

- removed classes: fd-notification__actions--dismiss, fd-notification--tabs and fd-notification__actions--popover

#### Avatar Group – new class for popover control [#2261](https://github.com/SAP/fundamental-styles/pull/2261)
Added `.fd-avatar-group__popover-control` class to `.fd-popover__control`.

Before:
```html
<div class="fd-popover__control">
    <div class="fd-avatar-group fd-avatar-group--group-type fd-avatar-group--m" 
         role="button" 
         tabindex="0" 
         aria-haspopup="true" 
         aria-expanded="false" 
         aria-label="Has popup type dialog Conjoined avatars, 6 avatars displayed, 8 avatars hidden, activate for complete list" 
         onclick="onPopoverClick('popover_avatar-group_tztuj');">
        <!-- Avatar group items and more button template here -->
    </div>
</div>
```

After:

```html
<div class="fd-popover__control fd-avatar-group__popover-control"
     role="button"
     tabindex="0"
     aria-haspopup="true"
     aria-expanded="false"
     aria-label="Has popup type dialog Conjoined avatars, 6 avatars displayed, 8 avatars hidden, activate for complete list"
     onclick="onPopoverClick('popover_avatar-group_tztuj');">
    <div class="fd-avatar-group fd-avatar-group--group-type fd-avatar-group--m">
        <!-- Avatar group items and more button template here -->
    </div>
</div>
```

#### Avatar Group – changed structure of uses Avatar component [#2261](https://github.com/SAP/fundamental-styles/pull/2261)
`role` changed to `img`, added `alt` and `title` instead of `aria-label`.

Before:
```html
<div class="fd-avatar-group__item">
    <span class="fd-avatar fd-avatar--m fd-avatar--circle fd-avatar--border" aria-label="John Carter">
        <i class="fd-avatar__icon sap-icon--account" role="presentation"></i>
    </span>
</div>
```

After:
```html
<div class="fd-avatar-group__item">
    <span class="fd-avatar fd-avatar--m fd-avatar--circle fd-avatar--border" role="img" alt="John Carter" title="John Carter">
        <i class="fd-avatar__icon sap-icon--account" role="presentation"></i>
    </span>
</div>
```

## 0.17.0

### Status Indicator - change BEM structure [#2204](https://github.com/SAP/fundamental-styles/pull/2204)

change class names from `fd-status-indicator-lg-text `to `fd-status-indicator__label--lg`
adding common status class for cs
Removed: `fd-status-indicator-critcal-text ` removed and used single status css class `fd-status-indicator-critical`
renamed class from fd-status-indicator--htext  to `fd-status-indicator--horizontal-label`

Before:

```html
<div class="fd-status-indicator fd-status-indicator--critical">
    <span class="fd-status-indicator--lg__text fd-status-indicator--positive__text">100%</span>
    <svg class="fd-status-indicator--lg--text" ...>....
....
</div>
...
```
After:
```html
<div class="fd-status-indicator fd-status-indicator--critical fd-status-indicator--lg">
    <span class=" fd-status-indicator__label--md">100%</span>
    <svg class="fd-status-indicator__svg" ...>....
....
</div>

...
```

#### Avatar - change `role` from `presentation` to `img` [#2169](https://github.com/SAP/fundamental-styles/pull/2169) - [more info](https://dequeuniversity.com/rules/axe/4.1/presentation-role-conflict?application=axeAPI)

Before:
```html
<span aria-label="John Doe"
      class="fd-avatar fd-avatar--m fd-avatar--circle fd-avatar--border fd-avatar--thumbnail"
      role="presentation"
      style="background-image: url('/assets/images/avatars/1.svg')"
...
```

After:
```html
<span aria-label="John Doe"
      class="fd-avatar fd-avatar--m fd-avatar--circle fd-avatar--border fd-avatar--thumbnail"
      role="img"
      style="background-image: url('/assets/images/avatars/1.svg')"
...
```

#### Generic Tile - profile image - change `role` from `presentation` to `img` [#2169](https://github.com/SAP/fundamental-styles/pull/2169) - [more info](https://dequeuniversity.com/rules/axe/4.1/presentation-role-conflict?application=axeAPI)

Before:
```html
<span aria-label="Profile Image"
      class="fd-tile__profile-img"
      role="presentation"
      style="background-image: url('assets/images/avatars/profile_image.png')"
...
```

After:
```html
<span aria-label="Profile Image"
      class="fd-tile__profile-img"
      role="img"
      style="background-image: url('assets/images/avatars/profile_image.png')"
...
```

#### popover - body - add `aria-label` [#2169](https://github.com/SAP/fundamental-styles/pull/2169) - [more info](https://dequeuniversity.com/rules/axe/4.1/aria-dialog-name?application=axeAPI)

Before:
```html
<section aria-hidden="false"
         class="fd-popover__body fd-popover__body--no-arrow"
         id="popoverHSF3"
         role="dialog">
         <header class="fd-popover__body-header">
...
```

After:
```html
<section aria-hidden="false"
         aria-label="Popover Content"
         class="fd-popover__body fd-popover__body--no-arrow"
         id="popoverHSF3"
         role="dialog">
         <header class="fd-popover__body-header">
...
```


### Responsive Table - new modifier [#2192](https://github.com/SAP/fundamental-styles/pull/2192)
- Now it's needed to add `fd-table--responsive` to all responsive tables.


### Responsive Table - Navigation Icon [#2157](https://github.com/SAP/fundamental-styles/pull/2157)

Before:

```html
<table class="fd-table">
  <thead class="fd-table__header">
...
  </thead>
  <tbody class="fd-table__body">
    <tr class="fd-table__row">
...
      <td class="fd-table__cell fd-table__cell--fit-content">
        <button aria-label="navigation" class="fd-button fd-button--transparent">
          <i class="sap-icon--navigation-right-arrow"></i>
        </button>
      </td>
    </tr>
```

After:

```html
<table class="fd-table">
  <thead class="fd-table__header">
...
  </thead>
  <tbody class="fd-table__body">
    <tr class="fd-table__row">
...
      <td class="fd-table__cell fd-table__cell--fit-content fd-table__cell--no-padding">
        <i class="fd-table__icon fd-table__icon--navigation sap-icon--slim-arrow-right" role="presentation"></i>
      </td>
    </tr>
```



## 0.16.0

## 0.15.1

### List
change in the markup for List Group Header, now the text is wrapped in a span with `fd-list__title` class.
Affected components: combobox-input, standard list, multi combobox, multi input, select

Before:
```html
<li role="listitem" class="fd-list__group-header">
    Group header 1
</li>
```
Now:
```html
<li role="listitem" class="fd-list__group-header">
    <span class="fd-list__title">Group header 1</span>
 </li>
```

## 0.15.0

### Bar - [#2064](https://github.com/SAP/fundamental-styles/pull/2064)

- use compact buttons in compact bars

#### Before

```html
<div class="fd-bar">
  <div class="fd-bar__left">
    <div class="fd-bar__element">
      <button aria-label="button" class="fd-button fd-button--transparent">
        <i class="sap-icon--navigation-left-arrow"></i>
      </button>
    </div>
...
  </div>
</div>
```

#### After

```html
<div class="fd-bar">
  <div class="fd-bar__left">
    <div class="fd-bar__element">
      <button aria-label="button" class="fd-button fd-button--transparent fd-button--compact">
        <i class="sap-icon--navigation-left-arrow"></i>
      </button>
    </div>
...
  </div>
</div>
```

### Layout Grid - [#1970](https://github.com/SAP/fundamental-styles/pull/1970)
- `no-gap` modifier has been changed to `no-horizontal-gap` and `no-vertical-gap`

### Update semantic icons in Object Status and Object List and remove the icon for neutral status - [#2062](https://github.com/SAP/fundamental-styles/pull/2062)

#### Before
```
  <span class="fd-object-status">
        <i class="fd-object-status__icon sap-icon--to-be-reviewed" role="presentation"></i>
        <span class="fd-object-status__text">Neutral</span>
  </span>
```

#### After
```
  <span class="fd-object-status">
        <span class="fd-object-status__text">Neutral</span>
  </span>
```

## 0.14.0

### Switch - [#1949](https://github.com/SAP/fundamental-styles/pull/1949)
Class naming of the Switch component has been changed:
#### FROM:
```sass
.fd-switch__label
    .fd-switch__text
    .fd-switch
        .fd-switch__input
        .fd-switch__wrapper
            .fd-switch__track
                .fd-switch__icon
                .fd-switch__handle
```

#### TO:
```sass
.fd-switch
    .fd-switch__text
    .fd-switch__control
        .fd-switch__input
        .fd-switch__slider
            .fd-switch__track
                .fd-switch__icon
                .fd-switch__handle
```


### Message Box - [#1945](https://github.com/SAP/fundamental-styles/pull/1945)
`.fd-message-box--no-icon` modifier class is removed. Now by default Message Boxes do not have icons.

Semantic icons are added separately: <i class="sap-icon--message-error"></i>

Before:
```html
<header class="fd-bar fd-bar--header fd-message-box__header">
    <div class="fd-bar__left">
        <div class="fd-bar__element">
             <h2 class="fd-title fd-title--h5">Warning</h2>
        </div>
    </div>
</header>
```

Now:
```html
<header class="fd-bar fd-bar--header fd-message-box__header">
    <div class="fd-bar__left">
        <div class="fd-bar__element">
             <i class="sap-icon--message-warning"></i>
             <h2 class="fd-title fd-title--h5">Warning</h2>
        </div>
    </div>
</header>
```

### Form Group - [#1881](https://github.com/SAP/fundamental-styles/pull/1881)
`fd-form-group__header` and `fd-form-group__header-text` added to give form groups a label.

### Dynamic Page- [#1924](https://github.com/SAP/fundamental-styles/pull/1924)
Remove modifier class `fd-dynamic-page__collapsible-header-container--collapsed`

## 0.13.0

### Inline Help - [#1871](https://github.com/SAP/fundamental-styles/pull/1871)
Remove component Inline Help

### Localization Editor - [#1756](https://github.com/SAP/fundamental-styles/pull/1756)
Remove component localization editor and classes `fd-localization-editor`, `fd-localization-editor__language`

### Form Select - [#1823](https://github.com/SAP/fundamental-styles/pull/1823)
Remove component form select and related classes `fd-form-select`

### Breadcrumb expand icon - [#1834](https://github.com/SAP/fundamental-styles/pull/1834)
Breadcrub expand icon requires to `sap-icon--slim-arrow-down` class to add an icon

## 0.12.0

### Layout grid - [#1736](https://github.com/SAP/fundamental-styles/pull/1736)
`fd-col--full` modifier added

### Title - [#1338](https://github.com/SAP/fundamental-styles/pull/1338/files)
`fd-title` element has been introduced inside:
- ActionBar:
  Before:
```html
  <h3 class="fd-action-bar__title">Page Title</h3>
```

After:
```html
<div class="fd-action-bar__title">
    <h1 class="fd-title fd-title--h3">Page Title</h1>
</div>
```

- Dialog: Before: `<h3 class="fd-dialog__title">` After: `<h3 class="fd-title fd-title--h5">`
- Layout Panel:

Before:
```html
<h3 class="fd-layout-panel__title">
  .fd-layout-panel__title
</h3>
```

After:
```html
<div class="fd-layout-panel__title">
    <h3 class="fd-title fd-title--h5">
        .fd-layout-panel__title
    </h3>
</div>
```
- Message Box
  Before: `class="fd-message-box__title"`
  After: `class="fd-title fd-title--h5"`




### Tile - [#1698](https://github.com/SAP/fundamental-styles/pull/1698/files) Icons inside fd-tile__action-close and fd-tile__action-indicator are moved to separated <i> elements with proper roles and sap-icon--* classes
Before:
```html
<button aria-label="close button" class="fd-button fd-button--compact fd-button--transparent fd-tile__action-close"></button>
<button aria-label="indicator button" tabindex="-1" class="fd-button fd-button--compact fd-button--transparent fd-tile__action-indicator"></button>
```

After:
```html
<button aria-label="close button" class="fd-button fd-button--compact fd-button--transparent fd-tile__action-close">
    <i class="sap-icon--decline" role="presentation"></i>
</button>
<button aria-label="indicator button" tabindex="-1" class="fd-button fd-button--compact fd-button--transparent fd-tile__action-indicator">
    <i class="sap-icon--overflow" role="presentation"></i>
</button>
```


### Card - Object Card Avatar [#1697](https://github.com/SAP/fundamental-styles/pull/1697)
Update Avatar markup reflecting the latest markup for Avatar. More info [here](https://github.com/SAP/fundamental-styles/wiki/Breaking-Changes#avatar---1644).

### Avatar - [#1644](https://github.com/SAP/fundamental-styles/pull/1644)
move the icon as a separate element

Before:
```html
<span class="fd-avatar fd-avatar--xs sap-icon--washing-machine" role="presentation"></span>
```

After:
```html
<span class="fd-avatar fd-avatar--xs" role="presentation">
    <i role="presentation" class="fd-avatar__icon sap-icon--washing-machine"></i>
</span>
```

### SideNavigation - [#1675](https://github.com/SAP/fundamental-styles/pull/1675)
A11y changes <span> had been changed to <i> and aria-hidden to role="presentation"
Before:
```html
<span aria-hidden="true" class="fd-nested-list__icon sap-icon--employee"></span>
```
After:
```html
<i role="presentation" class="fd-nested-list__icon sap-icon--employee"></i>
```

### Object Marker - [#1657](https://github.com/SAP/fundamental-styles/pull/1657)
There is added 1 new element `fd-object-marker__text`. A11y `role="presentation"` for icons with text and `aria-label` attribute for standalone icons

Before:
```html
<span class="fd-object-marker">
    <i class="sap-icon--user-edit fd-object-marker__icon"></i>
    Draft
</span>
```

After:
```html
<div class="fd-object-marker">
    <i class="fd-object-marker__icon sap-icon--user-edit" role="presentation"></i>
    <span class="fd-object-marker__text">Draft</span>
</div>
```


### Object Status - [#1655](https://github.com/SAP/fundamental-styles/pull/1655)
There are 2 new elements
`fd-object-status__icon` and `fd-object-status__text`

It brought breaking change:

Before:
```html
<span class="fd-object-status sap-icon--to-be-negative">Negative</span>
```

After:
```html
<span class="fd-object-status fd-object-status--negative">
    <i class="fd-object-status__icon sap-icon--status-negative" role="presentation"></i>
    <span class="fd-object-status__text">Negative</span>
</span>
```


### Switch - [#1652](https://github.com/SAP/fundamental-styles/pull/1652)
A11Y changes

Before:
```html
<span class="fd-switch__icon--off fd-switch__icon sap-icon--decline"></span>
```
After:
```html
<i role="presentation" class="fd-product-switch__icon sap-icon--home"></i>
```


### Tabs - Icon refactor - [#1646](https://github.com/SAP/fundamental-styles/pull/1646)
Icons have been moved to another `<i>` element
Before:
```html
<span class="fd-tabs__icon sap-icon--cart">
    <p class="fd-tabs__count">15</p>
</span>
```

After:
```html
<span class="fd-tabs__icon">
  <i class="sap-icon--cart" role="presentation"></i>
  <p class="fd-tabs__count">15</p>
</span>
```

Before:
```html
<button class="fd-button fd-button--transparent fd-button--compact fd-tabs__overflow" aria-label="See More"></button>
```

After:
```html
<button class="fd-button fd-button--transparent fd-button--compact fd-tabs__overflow" aria-label="See More">
        <i class="sap-icon--slim-arrow-down" role="presentation"></i>
</button>
```

### Tree - Icon refactor - [#1643](https://github.com/SAP/fundamental-styles/pull/1643)
Icons have been moved to another `<i>` element
Before:
```html
<button tabindex="0" class="fd-tree__expander" aria-label="Expander"></button>
```
After:
```html
<button tabindex="0" class="fd-tree__expander" aria-label="Expander">
     <i class="sap-icon--navigation-right-arrow" role="presentation"></i>
</button> 
```


### Notifications component refactored [#1567](https://github.com/SAP/fundamental-styles/pull/1567)
Removed classes: `fd-notification--information`, `fd-notification--success`, `fd-notification--warning`, `fd-notification--error`.

### File Uploader [#1638](https://github.com/SAP/fundamental-styles/pull/1638)
Adds a `div` node for screen reader accessibility and adjusted aria attributes on the `input`.

Before:
```html
<div class="fd-form-item">
    <div class="fd-file-uploader">
        <input 
          class="fd-input fd-file-uploader__input" 
          onclick="browseFile('input1');" 
          title="Select a file for uploading" 
          aria-label="Select a file for uploading"
          aria-live="polite"
          autocomplete="off"
          type="text" 
          id="browse_input1" 
          placeholder=" Choose a file for upload" 
          tabindex="-1"
          readonly>
        <button 
          class="fd-button"
          onclick="browseFile('input1');" 
          tabindex="0"
          id="file-uploader-button-1" 
          aria-label="Select a file for uploading">Browse...
        </button>
    </div>
    <input
      id="input1"
      class="fd-file-uploader__hidden"
      type="file"
      onchange="selectFile(this,'browse_input1')">
</div>
```

After:
```html
  <div class="fd-file-uploader">
    <input
      aria-label="File upload"
      class="fd-input fd-file-uploader__input" 
      onclick="browseFile('input1');" 
      title="Choose a file for upload" 
      type="text" 
      id="browse_input1" 
      autocomplete="off"
      placeholder="Choose a file for upload"
      readonly>
    <button 
      class="fd-button"
      onclick="browseFile('input1');" 
      id="file-uploader-button-1" 
      aria-label="Select a file for uploading">Browse...
    </button>
  </div>
  <div class="fd-file-uploader__hidden" aria-live="polite" aria-atomic="true"></div>
  <input
    id="input1"
    class="fd-file-uploader__hidden"
    type="file"
    onchange="selectFile(this,'browse_input1')">
```

### Panel [1576](https://github.com/SAP/fundamental-styles/pull/1576)
Convert the title from `h5` to `h4`

Before:
```html
<h5 class="fd-panel__title" id="asdASD123">Panel Header</h5>
```

After:
```html
<h4 class="fd-panel__title" id="asdASD123">Panel Header</h4>
```

### Table [#1563](https://github.com/SAP/fundamental-styles/pull/1563)
Remove incorrect `scope` attribute on `td` for navigatable rows

Before:
```html
<td class="fd-table__cell fd-table__cell--fit-content" scope="col">
    <button aria-label="navigation" class="fd-button fd-button--transparent">
        <i class="sap-icon--navigation-right-arrow"></i>
    </button>
</td>
```

After:
```html
<td class="fd-table__cell fd-table__cell--fit-content">
    <button aria-label="navigation" class="fd-button fd-button--transparent">
        <i class="sap-icon--navigation-right-arrow"></i>
    </button>
</td>
```

### Shellbar - mega menu [#1536](https://github.com/SAP/fundamental-styles/pull/1536)
Update mega menu example - add `<i>` for the icon

Before:
```html
<button class="fd-button fd-button--transparent fd-button--menu fd-shellbar__button--menu" onclick="onPopoverClick('9GLB26941');" aria-controls="9GLB26941" aria-haspopup="true" aria-expanded="false">
  <span class="fd-shellbar__title">Corporate Portal</span>
</button>
```

After:
```html
<button class="fd-button fd-button--transparent fd-button--menu fd-shellbar__button--menu" onclick="onPopoverClick('9GLB26941');" aria-controls="9GLB26941" aria-haspopup="true" aria-expanded="false">
  <span class="fd-shellbar__title">Corporate Portal</span>
  <i class="sap-icon--megamenu fd-shellbar__button--icon"></i>
</button>
```

### Message Strip - dismiss button markup [#1534](https://github.com/SAP/fundamental-styles/pull/1534)
Before:
```html
<button class="fd-button fd-button--transparent fd-button--compact fd-message-strip__close" aria-controls="ZvPBg609" aria-label="Close"></button>
```

After:
```html
<button class="fd-button fd-button--transparent fd-button--compact fd-message-strip__close" aria-controls="ZvPBg609" aria-label="Close">
  <i class="sap-icon--decline"></i>
</button>
```

### Calendar/Date picker - dismiss button [#1533](https://github.com/SAP/fundamental-styles/pull/1533)

remove class `fd-calendar__close-button` in calendar and datepicker
Before:
```html
<button type="button" class="fd-button fd-button--transparent fd-calendar__close-button fd-calendar__close-button--navigation" aria-label="Close"></button>
```

After:
```html
<button type="button" class="fd-button fd-button--transparent fd-calendar__close-button--navigation" aria-label="Close">
  <i class="sap-icon--decline"></i>
</button>
```

### Button

The button's markup with icon has been changed.

Before:
```html
<button class="fd-button sap-icon--*"></button>
```
After:
```html
<button class="fd-button">
    <i class=sap-icon--*></i>
</button>
```

**Menu Button**
- The icon is a separate `<i>` element
- The text is wrapped in a `<span>` with class `fd-button__text`

Before:
```html
<button class="fd-button fd-button--menu">Action Button</button>

<button class="fd-button fd-button--menu sap-icon--cart"></button>
```

After:
```html
<button class="fd-button fd-button--menu">
    <span class="fd-button__text">Action Button</span>
    <i class="sap-icon--slim-arrow-down"></i>
</button>

<button aria-label="Add to cart" class="fd-button fd-button--menu">
    <i class="sap-icon--cart"></i><i class="sap-icon--slim-arrow-down"></i>
</button>
```

### Panel - expand/collapse button [#1526](https://github.com/SAP/fundamental-styles/pull/1526)
Before:
```html
<div class="fd-panel__expand">
  <button class="fd-button fd-button--transparent fd-panel__button" aria-expanded="false" aria-haspopup="true" aria-controls="fghqwe321" ></button>
</div>
```

After:
```html
<div class="fd-panel__expand">
  <button class="fd-button fd-button--transparent fd-panel__button" aria-expanded="false" aria-haspopup="true" aria-controls="fghqwe321" >
    <i class="sap-icon--slim-arrow-right"></i>
  </button>
</div>
```

### Tree
* Removed classes:
  `fd-tree--header`, `fd-tree__row`, `fd-tree__row--header`, `fd-tree__col`, `fd-tree__col--control`, `fd-tree__control`, `fd-tree__col--actions`, `fd-tree__group`, `fd-tree__group--sublevel-*`


## 0.11.0

### Info Label refactoring [#1253](https://github.com/SAP/fundamental-styles/pull/1253)
* Removed `fd-info-label--only-icon` class. The existing `fd-info-label--icon` class can be used in both cases: Icon+Text and Icon Only

Old Markup:
```html
<span class="fd-info-label fd-info-label--accent-color-2 fd-info-label--only-icon sap-icon--upload-to-cloud"></span>
```
New Markup:
```html
<span class="fd-info-label fd-info-label--accent-color-2 fd-info-label--icon sap-icon--upload-to-cloud"></span>
```


### Time meridian markup changes [#1226](https://github.com/SAP/fundamental-styles/pull/1226)
![image](https://user-images.githubusercontent.com/10849982/87017857-cfb00880-c1d0-11ea-936d-ede85f02b446.png)


### Checkbox markup changes [#1220](https://github.com/SAP/fundamental-styles/pull/1220)
* Introduced new `.fd-checkbox__text` class, which should be used inside `.fd-checkbx__label` to wrap label content.

Old Markup:
```html
<input type="checkbox" class="fd-checkbox">
<label class="fd-checkbox__label">
    Apple
</label>
```
New Markup:
```html
<input type="checkbox" class="fd-checkbox">
<label class="fd-checkbox__label">
    <span class="fd-checkbox__text">Apple</span>
</label>
```

### Multiple Classes and CSS Variables [#1212](https://github.com/SAP/fundamental-styles/pull/1212)
* Removed classes: `fd-app`, `fd-ui`, `fd-ui--fixed`, `fd-ui__header`, `fd-ui__footer`, `fd-ui__app`, `fd-ui__main`, `fd-ui__overlay`, `fd-has-background-image`, `fd-has-background-fixed`, `fd-has-background-size-contain`, `fd-has-background-size-cover`, `fd-has-background-color-transparent`, `fd-has-background-color-none`, `fd-has-background-color-*`, `fd-has-border-radius-*`, `fd-has-border-*`, `fd-has-border-color-*`, `fd-has-box-shadow-none`, `fd-has-color-*`, `fd-display*`, `fd-has-text-transform-*`, `fd-has-font-weight-*`, `fd-has-font-style-*`, `fd-has-text-align-*`, `fd-has-float-*`, `fd-has-height-*`, `fd-has-margin-*`, `fd-has-padding-*`, `fd-has-type-*`, `fd-has-font-*`, `sap-icon--s`, `sap-icon--small`, `sap-icon--m`, `sap-icon--medium`, `sap-icon--l`, `sap-icon--large`, `sap-icon--xl`, `sap-icon--xlarge`, `sap-icon--animate-spin`, `sap-icon--animate-pulse`, `fd-nav+(--vertical)`, `fd-nav__item`, `.fd-nav__link`, `fd-product-tile`, `fd-product-tile__media`, `fd-product-tile__title`, `fd-product-tile__text`
* Removed variables: `--fd-color-*`, `--fd-background-color*`, `--fd-forms-*`, `--fd-padding*`, `--fd-width-*`, `--fd-section-*`
### Asset Upload [#1187](https://github.com/SAP/fundamental-styles/pull/1187)
* removed classes `fd-asset-upload`, `fd-asset-upload__label`, `fd-asset-upload__text`, `fd-asset-upload__message`, `fd-asset-upload__input`, `fd-asset-upload__label`, `fd-asset-upload__text`, `fd-asset-upload--no-icon`
### Product Menu [#1187](https://github.com/SAP/fundamental-styles/pull/1187)
* removed classes `fd-shellbar__product-menu`, `.fd-product-menu`, `fd-product-menu__control`
### Bar [#1186](https://github.com/SAP/fundamental-styles/pull/1186)
* renamed class `fd-bar--cosy` to `fd-bar--cozy`
### Overlay [#1184](https://github.com/SAP/fundamental-styles/pull/1184)
* removed classes fd-overlay, fd-overlay--alert, and fd-overlay--message-strip
### Date Picker [#1169](https://github.com/SAP/fundamental-styles/pull/1169)
* removed `aria-hidden="true"` from the calendar icon button
* added `aria-label="button"` from the calendar icon button
* replaced tag `header` with `div` and `footer` with `div`
### Tree component Fiori 3 refactoring  [#1151](https://github.com/SAP/fundamental-styles/pull/1151)
* Removed classes:
  `fd-tree--header`, `fd-tree__row`, `fd-tree__row--header`, `fd-tree__col`, `fd-tree__col--control`, `fd-tree__control`, `fd-tree__col--actions`, `fd-tree__group`, `fd-tree__group--sublevel-*`

### Popover with Input Message Group [#1148](https://github.com/SAP/fundamental-styles/pull/1148)
* removed class `fd-form-input-message-group` from the `div` with class `fd-popover`

### Pagination [#1147](https://github.com/SAP/fundamental-styles/pull/1147)
* removed `aria-selected` for the selected page
* added class `is-selected`

### Select [#1066](https://github.com/SAP/fundamental-styles/pull/1066)

Changes to `<ul class='fd-list'>`:
1. added `aria-labeledby` to `fd-list ul` connect to `id` on `fd-form-label`, see https://www.w3.org/TR/wai-aria-practices/examples/listbox/listbox-collapsible.html
1.  moved validation messages `div fd-list__message`  _outside_ of `fd-list ul` - `span` cannot be a descendent of `ul`
1. added `tabIndex=“-1” to `fd-list ul`: https://www.w3.org/TR/wai-aria-practices/examples/listbox/listbox-collapsible.html

Changes to disabled state:
1. removed “disabled” attribute from `fd-popover__control` as this is a `div` and cannot have  a `disabled` attribute
1. removed `disabled` attribute in favor of `aria-disabled=“true”`: When the action associated with a button is unavailable, the button has aria-disabled set to true. https://www.w3.org/TR/wai-aria-practices/#wai-aria-roles-states-and-properties-3

Changes to read-only state:
1. `aria-readonly` is not allowed on `role=“button”`, replaced with “is-readonly” class or readonly attribute https://www.w3.org/TR/2017/REC-wai-aria-1.1-20171214/#aria-readonly
> Note: There will be additional breaking changes for the underlying html of the read-only state.


### Shellbar [#1074](https://github.com/SAP/fundamental-styles/pull/1074)
1. Menu button now uses `fd-shellbar__button--user-menu` class instead of `fd-user-menu__control` and element should be `<button>` not `<div>`

### Table [#1042](https://github.com/SAP/fundamental-styles/pull/1042)
1. Removed Classes:
- **Elements:**
- fd-table__sort-column(--asc/--desc)
- fd-table__context-menu
- fd-table__context-menu-label
- **Modifiers:**
- fd-table__row(--success/--error/--warning/--information)

### Avatar [#1129](https://github.com/SAP/fundamental-styles/pull/1129)
`fd-has-background-color-accent-*` classes have been removed from Avatar markup

Before:
```html
<span class="fd-avatar fd-avatar--m sap-icon--money-bills fd-has-background-color-accent-1" role="presentation"></span>
```

After:
```html
<span class="fd-avatar fd-avatar--accent-color-1 fd-avatar--m sap-icon--money-bills" role="presentation"></span>
```


## 0.10.0
### Combobox, Multi-input and Breadcrumb Popover
* add `fd-popover__wrapper` to the markup of combobox, multi-input and breadcrumb's popover
### List Group
* List Group has been removed. Its successor is List [#983](https://github.com/SAP/fundamental-styles/pull/983)
### Badge, Label, Status Indicator
* Badge, Label, Status Indicator have been removed. Their successors are Info Label and Object Status [#989](https://github.com/SAP/fundamental-styles/pull/989)

### Panel
Renaming of the classes:  
`.fd-panel` => `.fd-layout-panel`    
`.fd-panel__header` => `.fd-layout-panel__header`    
`.fd-panel__title` => `.fd-layout-panel__title`    
`.fd-panel__actions` => `.fd-layout-panel__actions`   
`.fd-panel__footer` => `.fd-layout-panel__footer`

### Step Input [#986](https://github.com/SAP/fundamental-styles/pull/986)
* Introduced new component Step Input, which is using fd-input and fd-button classes.


### Tile and Product Tile
* Product Tile has been removed.
* Removed classes: `fd-tile__media`, `fd-tile__text`, `fd-tile__actions`, `fd-product-tile`, `fd-product-tile__media`, `fd-product-tile__content`, `fd-product-tile__title` and `fd-product-tile__text`
  *`fd-tile__title` is not  a child of `fd-tile__content` [#990](https://github.com/SAP/fundamental-styles/pull/990)

***
## 0.9.0
### Search Input [#949](https://github.com/SAP/fundamental-styles/pull/949)
* Search Input has been removed from "Patterns"
* `fd-search-input` and associated classes are no longer supported

### Menu [#855](https://github.com/SAP/fundamental-styles/pull/855)
* Menu bu default has box shadow. Use `fd-menu__list--no-shadow` or `fd-menu__sublist--no-shadow` to use menu without box-shadow. Components that require removal of default box shadow:
    * ActionBar
    * Button - menu
    * LocalizationEditor
    * Popover
    * Shellbar
    * Table
    * Tile
    * Tree
    * ContextualMenu
    * MultiInput
    * SearchInput
### Pagination [#922](https://github.com/SAP/fundamental-styles/pull/922)
- The markup for `...` has changed and it doesn't require to have the class `fd-pagination__link`
- the class `fd-pagination__link--more` has been renamed to `fd-pagination__more`


### Time Component [#801](https://github.com/SAP/fundamental-styles/pull/801)
- Completely New Markup for time component
- New compact/tablet modes


***
## 0.8.0

### ActionBar [#745](https://github.com/SAP/fundamental-styles/pull/745)
* `<p class="fd-action-bar__description--with-backBtn">` changed to `<p class="fd-action-bar__description fd-action-bar__description--back">`

### Calendar [#760](https://github.com/SAP/fundamental-styles/pull/760)
* Use new `fd-calendar__content--screen-reader-only` to denote screen reader-only content. Consumers should note the updated reference HTML to provide additional instructions when adding keyboard navigation.


### Font removal [#683](https://github.com/SAP/fundamental-styles/pull/683)
* Removed fonts (include icon font) from the distribution package. New instructions posted for consumers to include fonts: https://fundamental-styles.netlify.com/getting-started.html#project-configuration
* [@sap-theming/theming-base-content](https://github.com/SAP/theming-base-content) moved from dependency to peerDependency. Consuming libraries need to include this npm package in their own project.

***
## 0.7.0

### Validation States [#704](https://github.com/SAP/fundamental-styles/pull/704)
* `is-invalid` renamed to `is-error`
* `is-vaild` renamed to `is-success`
* `fd-table__row--valid` renamed to `fd-table__row--success`


### Modal/Dialog
* Removed Modal component from Fundamental Styles
* Introduce Dialog as successor of Modal. Dialog supports Fiori3 specification.
* Remove Overlay component support for Modal component. Dialog has its own integrated overlay.

### Button [#699](https://github.com/SAP/fundamental-styles/pull/699) [#708](https://github.com/SAP/fundamental-styles/pull/708)
* `fd-button-group` renamed to `fd-segmented-button`
* `fd-button--light` renamed to `fd-button--transparent`
* According to BEM methodology, button must start with `fd-button`
  class ```<button class="fd-button fd-button--positive fd-button--compact">Button</button>```
* Variable`$fd-animation--speed` renamed to `$fd-animation-speed`

***
## 0.6.0

### Removed
| Class and/or Component | PR |
| - | -|
| `fd-dropdown` | https://github.com/SAP/fundamental-styles/pull/609 |
| `fd-multi-input` | https://github.com/SAP/fundamental-styles/pull/609 |

### Message Strip
* Message Strip component is introduces as Alert component successor
* Message Strip component support same features as Alert component

### Alert
* Alert is deprecated and replaced by Message Strip component
* Alert is temporarily supported and is going to be completely removed with next release

### Combobox
* Combobox now uses `fd-list--dropdown` class for list wrapper

### Multi Input
* Multi Input now uses `fd-list--dropdown` class for list wrapper
* `fd-list__input`, `fd-list__label` and `fd-list__title` should be used to build `multi-input` component.

### Select
* Select Input now uses `fd-list--dropdown` class for list wrapper
* Select got new class fd-select__button. Before it was pseudo element, but we should get rid of pseudo elements unnecessary usage.

### Shellbar
* Shellbar buttons must have new class `fd-shellbar__button`
* User menu control `div` must have classes `fd-button fd-shellbar__button fd-user-menu__control`
* User menu popover body must have classes `fd-popover__body--no-arrow fd-popover__body--right`
* Product menu control button must have classes `fd-button--light fd-button--menu fd-shellbar__button--menu` and no longer has class `fd-product-menu__control`
* Product menu popover body must have class `fd-popover__body--no-arrow"` and no longer has class `fd-popover__body--right`
* Shellbar search input no longer has `<div class="fd-search-input">`
* Shellbar search input group div must have new class `fd-shellbar__input-group`
* Shellbar search input group input must have new class `fd-shellbar__input-group__input`
* Shellbar search input group addon must have new class `fd-shellbar__input-group__addon`
* Shellbar search input group button must have new class `fd-shellbar__button`
* Shellbar action button counter notifications must have new class `fd-shellbar__counter--notification`

### Page
* Removed class `fd-page__header`. Bar component is now used for Page/Container header.

### Popover
* Removed class `fd-popover__body-header--with-subheader`. For both cases (header with or without subheader use `fd-popover__body-header`). The Bar element is handling the case when Header is followed by a Subheader.
* Removed class `fd-popover__body-subheader`.
* Removed all `--compact` modifier classes: `fd-popover__body-header--compact`, `fd-popover__body-subheader--compact`, `fd-popover__body-footer--compact`.

### Switch
* Removed `fd-switch--no-text` modifier class. A switch with no labels on sides is achieved with no modifier class.



***
## 0.5.0

### Removed
| Class and/or Component | PR |
| - | -|
| `fd-toggle` renamed to `fd-switch` | https://github.com/SAP/fundamental-styles/pull/492 |
| `fd-toggle(--xs, --s, --m, --l, --xl)` | https://github.com/SAP/fundamental-styles/pull/492 |
| `fd-dropdown` | https://github.com/SAP/fundamental-styles/pull/609 |
| `fd-multi-input` | https://github.com/SAP/fundamental-styles/pull/609 |


## Breadcrumb
* New overflow popover usage

## Switch/Toggle
* `fd-toggle` became `fd-switch`
* Completely new structure of toggle in every mode. Added classes:
* `fd-switch__text` - To put some text (max 3 chars) inside toggle. `fd-switch__wrapper`, `fd-switch__track`, `fd-switch__handle`.
* Removed size classes (--xs, --s, --m, --l, --xl)


## Tabs:
* No more disabled state for tabs (if it's disabled, it shouldn't be visible)
* Compact mode is added to tabs fd-tabs--compact
* Semantic mode added to tabs fd-tabs__item-- + success / warning / information / error / neutral
* Filter / Process / Icon Only modes added to tabs.
* Completely new structure of `fd-tab` component

## Token

* Right now the close icon is not pseudo element. It is used as a normal button with class `fd-token__close`
```html
    <button class="fd-token__close"></button>
```


* The text should be wrapped in element with `fd-token__text` class.

***
## 0.4.0

### Removed
| Class and/or Component | PR |
| - | -|
| `fd-input-group--compact` | [#489](https://github.com/SAP/fundamental-styles/pull/489) |
| `fd-input-item--inline` | [#451](https://github.com/SAP/fundamental-styles/pull/451) |
| `fd-form-message--help` | [#419](https://github.com/SAP/fundamental-styles/pull/419) |
| `fd-button--medium`| [#386](https://github.com/SAP/fundamental-styles/pull/386)  |
| `fd-active-pressed-selected`| [#379](https://github.com/SAP/fundamental-styles/pull/379)  |
| `fd-side-nav__list`, `fd-side-nav__item`, `fd-side-nav__link`, `fd-side-nav__group`, `fd-side-nav__title`, `fd-side-nav__sublist`, `fd-side-nav__subitem`, `fd-side-nav__sublink`, `fd-side-nav__icon`, `fd-side-nav--icons`| [#380](https://github.com/SAP/fundamental-styles/pull/380) |

## Alert:
* `fd-alert__close` button now requires to be used along with standard `fd-button`, `fd-button--light` and `fd-button--compact` classes.
  Previous:
```html 
<button class="fd-alert__close"></button>
```
Now:
```html
<button class="fd-button fd-button--light fd-button--compact fd-alert__close"></button>
``` 

## BusyIndicator: [#411](https://github.com/SAP/fundamental-styles/issues/411)
* There is completely new `busy-indicator`
* example:
```html
<div class="fd-busy-indicator--l" aria-hidden="false" aria-label="Loading">
    <div class="fd-busy-indicator--circle-0"></div>
    <div class="fd-busy-indicator--circle-1"></div>
    <div class="fd-busy-indicator--circle-2"></div>
</div>
```
### Forms [#419]
* To mark field required, it's needed to put `fd-form-label--required` class to `fd-form-label`
* There are 4 new states, which can be added to form elements (`is-invalid`, `is-valid`, `is-information`, `is-warning`
* There is new class `fd-form-item--horizontal`, that allows to put label and input element in same line.
* Added `fd-form-label--inline-help` for forms item with inline help.
* Messages can have own states also like above. To add state it's needed to pass class name with modifier ex. `fd-form-message--information`
* [#472](https://github.com/SAP/fundamental-styles/pull/472) Messages should be used with `fd-popover`. The message is not supposed to be all the time visible.
  Example:
  Before:
```html
<div class="fd-form-item">
    <label class="fd-form-label" for="input-2">
        Valid Input:
    </label>
    <input class="fd-input is-valid" type="text" id="input-2">
    <span class="fd-form-message fd-form-message--success">Success message</span>
</div>
```
Now:
```html
<div class="fd-form-item fd-has-margin-none fd-popover">
    <label class="fd-form-label" for="input-1">Valid input:</label>
    <div class="fd-form-input-message-group">
        <input class="fd-input is-valid fd-popover__control" type="text" id="input-1" placeholder="Field placeholder text" aria-label="Image label" aria-controls="popoverB2" aria-expanded="false" aria-haspopup="true">
        <span class="fd-popover__body fd-popover__body--no-arrow fd-form-message fd-form-message--success" aria-hidden="true" id="popoverB2">Success message</span>
    </div>
</div>
```

### InputGroup: [#350](https://github.com/SAP/fundamental-styles/pull/350)
* `button` elements inside InputGroup components need `fd-input-group__button` class added

### InputGroup: [#442](https://github.com/SAP/fundamental-styles/pull/442)
* There is way to add state to input group element, by adding class  (`is-invalid`, `is-valid`, `is-information`, `is-warning`)
* Disabled mode can be achieved by adding `is-disabled`, to `input-group` component.
* [#489](https://github.com/SAP/fundamental-styles/pull/489) - compact mode (old) `fd-input-group--compact` now should be added to `input` and `addons`

### Toggle: [#419](https://github.com/SAP/fundamental-styles/pull/419)
* Now it requires to add `fd-form-label--toggle` to `label`, containing `fd-toggle`

### Menu: [#364](https://github.com/SAP/fundamental-styles/pull/364)
* `<div class="fd-menu__addon-before"></div>` above `<a class="fd-menu-item">` for icons, replaced with `<span class="fd-menu__addon-before"></span>` inside of `<a class="fd-menu-item">`

### Product Switcher: [#373](https://github.com/SAP/fundamental-styles/pull/373)
* rename component to `ProductSwitch`
* outer `div`: `fd-product-switcher` -> `fd-product-switch`
* popover control `button`:
    * `fd-shellbar__button` -> `fd-product-switch__control`
    * add `aria-label` (already should have `aria-controls`, `aria-haspopup="true"`, `aria-expanded`)
* `div` inside popover: `fd-product-switcher__body` -> `fd-product-switch__body`
* `nav` removed
* `ul`: `fd-product-switcher__body--list` -> `fd-product-switch__list`
* `li`: `fd-product-switcher__body--list-item` -> `fd-prduct-switch__item` (this is where `selected` is added
* `div` inside `li`:
    * if icon, `span` `fd-product-switcher__product-icon` -> `div` `fd-product-switch__icon`
    * if text, `fd-product-switch__text`
* `div` inside `div` inside `li`:
    * title: `span` `fd-product-switcher__product-title` -> `div` `fd-product-switch__title`
    * subtitle: did not exist -> `fd-product-switch__subtitle`

### Calendar: [#410](https://github.com/SAP/fundamental-styles/pull/410)
* Converts the month and year selection from a `ul` to a `table` with `role="grid"`
```html
<table class="fd-calendar__table" role="grid">
    <tbody class="fd-calendar__group">
	<tr class="fd-calendar__row">
	    <td class="fd-calendar__item fd-calendar__item--current">
		<span class="fd-calendar__text" role="button">Jan.</span>
	...
```
* Adds `role="button"` to each selectable calendar item
* Adds `aria-selected` attribute to the currently-selected calendar item.
* removed `fd-calendar__list`

### SideNav: [#380](https://github.com/SAP/fundamental-styles/pull/380)

### RadioButtons and Checkboxes:
* Right now the pseudo element (:before) is created for `label` element (fd-checkbox__label / fd-radio__label)
* The structure of these components are completely different
  Before
```html
<label class="fd-form-label fd-form-label--radio" for="pDidh761">
    <input type="radio" class="fd-radio" id="pDidh761" name="radio">Field label
</label>
```
Now:
```html
<input type="radio" class="fd-radio" id="pDidh761" name="radio">
<label class="fd-radio__label" for="pDidh761">
    Field label
</label>
```

### ProductSwitch: [#396](https://github.com/SAP/fundamental-styles/pull/396)
* add `tabIndex="0"` to `<li class="fd-product-switch__item"`

## 0.3.0 (skipped)

## 0.2.0


### Infrastructure
* `src` directory is now the ONLY published folder and will contain compiled ie11 compatible css for each component. We are not publishing `scss` directory. Although, fonts, icons and images will be copied into `dist` folder until another solution is created.

### Removed
| Class and/or Component | PR |
| - | -|
| `fd-button--action-bar`| https://github.com/SAP/fundamental-styles/pull/298  |
| `fd-button--main`| https://github.com/SAP/fundamental-styles/pull/298 |
| `fd-button--toolbar` | https://github.com/SAP/fundamental-styles/pull/78 |
| `fd-button--shell` | https://github.com/SAP/fundamental-styles/pull/305 |
| `fd-mega-menu` | https://github.com/SAP/fundamental-styles/pull/59 |
| `fd-global-nav` | https://github.com/SAP/fundamental-styles/pull/59 |
| `fd-tag` | https://github.com/SAP/fundamental-styles/pull/57 |
| `tile-grid`| https://github.com/SAP/fundamental-styles/pull/295 |
| `panel-grid` | https://github.com/SAP/fundamental-styles/pull/295 |
| `fd-form__item--check`| https://github.com/SAP/fundamental-styles/pull/290 |
| `fd-product-switcher` (now packaged inside `fd-shellbar`) | https://github.com/SAP/fundamental-styles/pull/286, https://github.com/SAP/fundamental-styles/pull/305 |
| `fd-timepicker` | https://github.com/SAP/fundamental-styles/pull/285 |
| `fd-localization-editor__button` | https://github.com/SAP/fundamental-styles/pull/276 |
| `fd-product-menu` (now packaged inside `fd-shellbar`) | https://github.com/SAP/fundamental-styles/pull/267, https://github.com/SAP/fundamental-styles/pull/305 |
| `fd-datepicker` | https://github.com/SAP/fundamental-styles/pull/260 |
| `fd-contextual-menu` | https://github.com/SAP/fundamental-styles/pull/259 |
| `fd-combobox-input` | https://github.com/SAP/fundamental-styles/pull/257 |
| `fd-user-menu` | https://github.com/SAP/fundamental-styles/pull/252 |
| `fd-input-group--no-border`, `fd-input-group--compact`, `fd-input-group__button`, `fd-input-group__button--step-up`, `fd-input-group__button--step-down`, `fd-input-group__button--clear`, `fd-input-group--before`, `fd-input-group--after `, `fd-input-group__addon--before`, `fd-input-group__addon--after` | https://github.com/SAP/fundamental-styles/pull/307 |
| `.fd-search-input` (now packaged inside `fd-shellbar`) | https://github.com/SAP/fundamental-styles/pull/305 |  
| `fd-shellbar__product`, `fd-shellbar__actions`, `fd-shellbar__copilot`, `fd-shellbar__action--show-always`, `fd-product-menu__title` | https://github.com/SAP/fundamental-styles/pull/305 |
| `fd-modal-actions` | https://github.com/SAP/fundamental-styles/pull/308 |
| `fd-segmented-button` | https://github.com/SAP/fundamental-styles/pull/308 |

### Class Name Changes
| Previous | New | PR |
|-|-|-|
| `fd-button--secondary` | `fd-button--light` | https://github.com/SAP/fundamental-styles/pull/206 |
| `fd-form__label`| `fd-form-label` | https://github.com/SAP/fundamental-styles/pull/290 |
| `fd-form__item` |`fd-form-item(--inline)` | https://github.com/SAP/fundamental-styles/pull/290 |
| `fd-form__control`|`fd-input`, `fd-radio`, `fd-checkbox`, `fd-textarea`, `fd-form-select` | https://github.com/SAP/fundamental-styles/pull/290 |
| `fd-form__group` |`fd-form-group` | https://github.com/SAP/fundamental-styles/pull/290 |
| `fd-form__message` |`fd-form-message( --warning,--error,--help) ` | https://github.com/SAP/fundamental-styles/pull/290 |
| `fd-form__set` |`fd-fieldset(--legend)` | https://github.com/SAP/fundamental-styles/pull/290 |  
| `fd-localization-editor__list` on `<ul>` | `fd-localization-editor__language` on `<li>` | https://github.com/SAP/fundamental-styles/pull/276 |
|`fd-table__fixed-col` | `fd-table__fixed-cell` | https://github.com/SAP/fundamental-styles/pull/278 |
|`fd-shellbar__group--start` | `fd-shellbar__group--product` | https://github.com/SAP/fundamental-styles/pull/305 |
|`fd-shellbar__group--middle` | `fd-shellbar__group--copilot` | https://github.com/SAP/fundamental-styles/pull/305 |
|`fd-shellbar__group--end` | `fd-shellbar__group--actions` | https://github.com/SAP/fundamental-styles/pull/305 |
|`fd-shellbar__action--collapse` | `fd-shellbar__action--mobile` | https://github.com/SAP/fundamental-styles/pull/305 |
|`fd-shellbar__action--collapsible` | `fd-shellbar__action--desktop` | https://github.com/SAP/fundamental-styles/pull/305 |

## Other
| Notes | PR |
|-|-|
| `fd-overlay` now packaged with `fd-modal` and `fd-alert`, not available as own component ||
| `fd-modal__close` no longer includes icon styles, now requires an additional `.sap-icon--*` class on the button | https://github.com/SAP/fundamental-styles/pull/256 |
| `fd-table` now requires the following child classes: `fd-table__header`, `class="fd-table__body`, `fd-table__row`, `fd-table__cell`| https://github.com/SAP/fundamental-styles/pull/278 |
| `fd-time` has been simplified to be added directly to the `<input>`, no longer needs wrapping `<div>` | https://github.com/SAP/fundamental-styles/pull/269 |
| `fd-toggle` now requires child `<input>` to have class `fd-toggle__input` | https://github.com/SAP/fundamental-styles/pull/227 |
| `fd-tile` now requires child `<p>` to have class `fd-tile__text` | https://github.com/SAP/fundamental-styles/pull/206 |
| `fd-spinner` now requires child `<div>` to have class `fd-spinner__body` | https://github.com/SAP/fundamental-styles/pull/130 UPDATE DOCS SITE |
| `fd-alert` now requires child `<p>` to have class `fd-alert__text` | https://github.com/SAP/fundamental-styles/pull/123 UPDATE DOCS SITE |


## Additional notes
* do not rely on `aria` selectors for style changes. Use `is-disabled`, `is-hidden`, etc.
* we are no longer using element selectors, if you want style on an element, it must have a fundamental-styles class name.
* no longer supporting selecting inputs by type - must use class name.