# Ex09 Event Registration Web Application
## Date:7/12/2026

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:
index.html
```python
  <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="styleguide.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-compact" ><img class="element" src="img/1.png" />
<div class="form-register" ><div class="input-field" ><div class="label" >Register Number</div>
<div class="input" ><div class="text-wrapper" >Value</div></div></div>
<div class="input-field" ><div class="label" >Password</div>
<div class="input" ><div class="text-wrapper" >Value</div></div></div>
<button class="button-group" ><button class="button" ><div class="div" >Register</div></button></button></div>
<div class="frame" ><div class="frame-wrapper" ><div class="frame-2" ></div></div></div>
<div class="hackathon-title" ><div class="text-wrapper-2" >SEC Hackathon</div></div></div>
</body>
</html>
```
globals.css
```python
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter";
  src: local("Inter");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Bold";
  src: local("Inter-Bold");
}
style.css
```python
.android-compact {
  background-color: #ffffff;
  width: 100%;
  min-width: 412px;
  min-height: 917px;
  position: relative;
}

.android-compact .element {
  position: absolute;
  top: 0;
  left: 0;
  width: 412px;
  height: 917px;
  aspect-ratio: 0.8;
  object-fit: cover;
}

.android-compact .form-register {
  display: flex;
  flex-direction: column;
  width: 329px;
  height: 357px;
  align-items: flex-start;
  gap: var(--size-space-600);
  padding: var(--size-space-600);
  position: absolute;
  top: 288px;
  left: 42px;
  background-color: var(--color-scheme-accents-yellow);
  border-radius: var(--size-radius-200);
  border: 1px solid;
  border-color: var(--color-border-default-default);
}

.android-compact .input-field {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: var(--size-space-200);
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.android-compact .label {
  position: relative;
  align-self: stretch;
  margin-top: -1px;
  font-family: var(--body-base-font-family);
  font-weight: var(--body-base-font-weight);
  color: var(--color-text-default-default);
  font-size: var(--body-base-font-size);
  letter-spacing: var(--body-base-letter-spacing);
  line-height: var(--body-base-line-height);
  font-style: var(--body-base-font-style);
}

.android-compact .input {
  display: flex;
  min-width: 120px;
  align-items: center;
  padding: var(--size-space-300) var(--size-space-400) var(--size-space-300)
    var(--size-space-400);
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
  margin-bottom: -1px;
  margin-left: -1px;
  margin-right: -1px;
  background-color: var(--color-scheme-accents-green);
  border-radius: var(--size-radius-200);
  overflow: hidden;
  border: 1px solid;
  border-color: var(--color-border-default-default);
}

.android-compact .text-wrapper {
  position: relative;
  flex: 1;
  margin-top: -0.5px;
  font-family: var(--single-line-body-base-font-family);
  font-weight: var(--single-line-body-base-font-weight);
  color: var(--color-text-default-tertiary);
  font-size: var(--single-line-body-base-font-size);
  letter-spacing: var(--single-line-body-base-letter-spacing);
  line-height: var(--single-line-body-base-line-height);
  font-style: var(--single-line-body-base-font-style);
}

.android-compact .button-group {
  all: unset;
  box-sizing: border-box;
  display: flex;
  align-items: center;
  gap: var(--size-space-400);
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.android-compact .button {
  all: unset;
  box-sizing: border-box;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: var(--size-space-200);
  padding: var(--size-space-300);
  position: relative;
  flex: 1;
  flex-grow: 1;
  background-color: var(--color-background-brand-default);
  border-radius: var(--size-radius-200);
  overflow: hidden;
  border: 1px solid;
  border-color: var(--color-border-brand-default);
}

.android-compact .div {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: var(--single-line-body-base-font-family);
  font-weight: var(--single-line-body-base-font-weight);
  color: var(--color-text-brand-on-brand);
  font-size: var(--single-line-body-base-font-size);
  letter-spacing: var(--single-line-body-base-letter-spacing);
  line-height: var(--single-line-body-base-line-height);
  white-space: nowrap;
  font-style: var(--single-line-body-base-font-style);
}

.android-compact .frame {
  display: flex;
  flex-direction: column;
  width: 120px;
  align-items: flex-start;
  gap: 10px;
  padding: 10px;
  position: absolute;
  top: 74px;
  left: 44px;
}

.android-compact .frame-wrapper {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  padding: 10px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.android-compact .frame-2 {
  position: relative;
  width: 100px;
  height: 100px;
  margin-left: -10px;
  margin-right: -10px;
}

.android-compact .hackathon-title {
  display: flex;
  width: 329px;
  height: 52px;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 224px;
  left: calc(50.00% - 164px);
  background-color: var(--color-scheme-backgrounds-primary-elevated);
  border-radius: 8px;
  overflow: hidden;
}

.android-compact .text-wrapper-2 {
  position: relative;
  width: fit-content;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: var(--color-scheme-accents-yellow);
  font-size: 30px;
  letter-spacing: -0.7px;
  line-height: 36px;
  white-space: nowrap;
}
```
styleguide.css
```python
:root {
  --ttt-font-family: "Roboto", Helvetica;
  --ttt-font-weight: 500;
  --ttt-font-size: 57px;
  --ttt-letter-spacing: -0.25px;
  --ttt-line-height: 64px;
  --ttt-font-style: normal;
  --body-base-font-family: "Inter", Helvetica;
  --body-base-font-weight: 400;
  --body-base-font-size: 16px;
  --body-base-letter-spacing: 0px;
  --body-base-line-height: 139.9999976158142%;
  --body-base-font-style: normal;
  --single-line-body-base-font-family: "Inter", Helvetica;
  --single-line-body-base-font-weight: 400;
  --single-line-body-base-font-size: 16px;
  --single-line-body-base-letter-spacing: 0px;
  --single-line-body-base-line-height: 100%;
  --single-line-body-base-font-style: normal;
  --color-text-default-default: var(--color-primitives-gray-900);
  --color-text-default-tertiary: var(--color-primitives-gray-400);
  --color-text-brand-on-brand: var(--color-primitives-brand-100);
  --color-border-default-default: var(--color-primitives-gray-300);
  --color-background-brand-default: var(--color-primitives-brand-800);
  --color-border-brand-default: var(--color-primitives-brand-800);
  --color-scheme-accents-yellow: var(--color-contrast-light-accents-yellow);
  --color-scheme-accents-green: var(--color-contrast-light-accents-green);
  --color-scheme-backgrounds-primary-elevated: var(
    --color-contrast-light-backgrounds-primary-elevated
  );
  --size-space-400: 16px;
  --size-space-300: 12px;
  --size-radius-200: 8px;
  --size-space-200: 8px;
  --size-space-600: 24px;
  --color-primitives-gray-900: rgba(30, 30, 30, 1);
  --color-primitives-white-1000: rgba(255, 255, 255, 1);
  --color-primitives-gray-400: rgba(179, 179, 179, 1);
  --color-primitives-white-400: rgba(255, 255, 255, 0.4);
  --color-primitives-brand-100: rgba(245, 245, 245, 1);
  --color-primitives-brand-900: rgba(30, 30, 30, 1);
  --color-primitives-gray-300: rgba(217, 217, 217, 1);
  --color-primitives-gray-600: rgba(68, 68, 68, 1);
  --color-primitives-brand-800: rgba(44, 44, 44, 1);
  --color-contrast-light-accents-yellow: rgba(255, 204, 0, 1);
  --color-contrast-dark-accents-yellow: rgba(255, 214, 0, 1);
  --color-contrast-light-accents-green: rgba(52, 199, 89, 1);
  --color-contrast-dark-accents-green: rgba(48, 209, 88, 1);
  --color-contrast-light-backgrounds-primary-elevated: rgba(255, 255, 255, 1);
  --color-contrast-dark-backgrounds-primary-elevated: rgba(28, 28, 30, 1);
}

/*

To enable a theme in your HTML, simply add one of the following data attributes to an HTML element, like so:

<body data-color-mode="SDS-light">
    <!-- the rest of your content -->
</body>

You can apply the theme on any DOM node, not just the `body`

*/

[data-color-mode="SDS-light"] {
  --color-text-default-default: var(--color-primitives-gray-900);
  --color-text-default-tertiary: var(--color-primitives-gray-400);
  --color-text-brand-on-brand: var(--color-primitives-brand-100);
  --color-border-default-default: var(--color-primitives-gray-300);
  --color-background-brand-default: var(--color-primitives-brand-800);
  --color-border-brand-default: var(--color-primitives-brand-800);
}

[data-color-mode="SDS-dark"] {
  --color-text-default-default: var(--color-primitives-white-1000);
  --color-text-default-tertiary: var(--color-primitives-white-400);
  --color-text-brand-on-brand: var(--color-primitives-brand-900);
  --color-border-default-default: var(--color-primitives-gray-600);
  --color-background-brand-default: var(--color-primitives-brand-100);
  --color-border-brand-default: var(--color-primitives-brand-100);
}

[data-color-scheme-mode="light"] {
  --color-scheme-accents-yellow: var(--color-contrast-light-accents-yellow);
  --color-scheme-accents-green: var(--color-contrast-light-accents-green);
  --color-scheme-backgrounds-primary-elevated: var(
    --color-contrast-light-backgrounds-primary-elevated
  );
}

[data-color-scheme-mode="dark"] {
  --color-scheme-accents-yellow: var(--color-contrast-dark-accents-yellow);
  --color-scheme-accents-green: var(--color-contrast-dark-accents-green);
  --color-scheme-backgrounds-primary-elevated: var(
    --color-contrast-dark-backgrounds-primary-elevated
  );
}

[data-color-contrast-mode="default"] {
  --color-contrast-light-accents-yellow: rgba(255, 204, 0, 1);
  --color-contrast-dark-accents-yellow: rgba(255, 214, 0, 1);
  --color-contrast-light-accents-green: rgba(52, 199, 89, 1);
  --color-contrast-dark-accents-green: rgba(48, 209, 88, 1);
}

[data-color-contrast-mode="increased-contrast"] {
  --color-contrast-light-accents-yellow: rgba(161, 106, 0, 1);
  --color-contrast-dark-accents-yellow: rgba(254, 223, 67, 1);
  --color-contrast-light-accents-green: rgba(0, 137, 50, 1);
  --color-contrast-dark-accents-green: rgba(74, 217, 104, 1);
}
```
## OUTPUT:
![alt text](<Screenshot 2026-12-09 175215.png>)

## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
