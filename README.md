# Ex09 Event Registration Web Application
## Date: 15/12/2026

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


```
android medium-1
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
<div class="android-medium" ><img class="image" src="img/image-1.png" />
<div class="glowlab-generated" ><div class="foundation" ></div>
<div class="night-body" ></div>
<div class="cobalt-field" ></div>
<div class="blue-glow-upper-left" ></div>
<div class="shadow-veil-upper" ></div>
<div class="div" ></div>
<div class="shadow-veil-middle" ></div>
<div class="shadow-veil-upper-2" ></div>
<div class="cobalt-glow-middle" ></div>
<div class="cobalt-glow-middle-2" ></div>
<div class="blue-glow-centre" ></div>
<div class="blue-glow-middle" ></div>
<div class="blue-glow-lower-left" ></div>
<div class="blue-glow-lower" ></div>
<div class="blue-glow-lower-2" ></div>
<div class="pale-cyan-glow-lower" ></div>
<div class="shadow-veil-lower" ></div>
<div class="blue-glow-middle-2" ></div>
<img class="img" src="img/cyan-sweep.svg" />
<img class="img" src="img/blue-sweep.svg" />
<div class="blue-glow-upper-left-2" ></div>
<img class="img" src="img/blue-sweep-2.svg" />
<div class="surface-edge" ></div>
<div class="building-blocks" ><div class="hour" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >12</div></div></div></div>
<div class="container-wrapper" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >11</div></div></div></div>
<div class="div-wrapper" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >10</div></div></div></div>
<div class="hour-2" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >9</div></div></div></div>
<div class="hour-3" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >8</div></div></div></div>
<div class="hour-4" ><div class="img" ><img class="line" src="img/line.svg" /></div>
<div class="state-layer-wrapper" ><div class="state-layer" ><div class="hour-5" >7</div></div></div></div>
<div class="hour-6" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >6</div></div></div></div>
<div class="hour-7" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >5</div></div></div></div>
<div class="hour-8" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >4</div></div></div></div>
<div class="hour-9" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >3</div></div></div></div>
<div class="hour-10" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >2</div></div></div></div>
<div class="hour-11" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >1</div></div></div></div>
<div class="center-ellipse" ></div></div></div>
<div class="clockface" ><div class="ellipse" ></div>
<img class="hour-ticks" src="img/hour-ticks.svg" />
<img class="minute-ticks" src="img/minute-ticks.svg" />
<div class="text-wrapper-2" >1</div>
<div class="text-wrapper-3" >2</div>
<div class="text-wrapper-4" >3</div>
<div class="text-wrapper-5" >4</div>
<div class="text-wrapper-6" >5</div>
<div class="text-wrapper-7" >6</div>
<div class="text-wrapper-8" >7</div>
<div class="text-wrapper-9" >8</div>
<div class="text-wrapper-10" >9</div>
<div class="text-wrapper-11" >10</div>
<div class="text-wrapper-12" >11</div>
<div class="text-wrapper-13" >12</div>
<img class="hour-hand" src="img/hour-hand.svg" />
<img class="minute-hand" src="img/minute-hand.svg" />
<div class="ellipse-2" ></div></div>
<div class="eye-catching-button" ><button class="button" ><div class="start-your-free" >REGISTER NOW</div></button></div></div>
</body>
</html>

global.css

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
/* @FONTWARNING[{"type": "restricted", "family": "Roboto", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Roboto";
  src: local("Roboto");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Bold";
  src: local("Inter-Bold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Lato-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Lato-Bold";
  src: local("Lato-Bold");
}

style.css
.android-medium {
  background-color: #ffffff;
  width: 100%;
  min-width: 700px;
  min-height: 840px;
  position: relative;
}

.android-medium .image {
  position: absolute;
  top: 0;
  left: 0;
  width: 700px;
  height: 840px;
  aspect-ratio: 0.59;
  object-fit: cover;
}

.android-medium .glowlab-generated {
  position: absolute;
  width: calc(100% - 465px);
  height: calc(100% - 587px);
  top: 31px;
  left: 20px;
  background-color: #010527;
  border-radius: 28px;
  overflow: hidden;
  box-shadow:
    inset 0px 1.8px 9px #0a33cb0f,
    inset 0px -1.8px 15px #0267ff0d,
    inset 0px 12px 60px #0105270d;
}

.android-medium .foundation {
  position: absolute;
  width: 100%;
  height: 100%;
  top: 0;
  left: 0;
  border-radius: 28px;
  background: linear-gradient(
    180deg,
    rgba(1, 8, 50, 1) 0%,
    rgba(3, 13, 50, 1) 100%
  );
}

.android-medium .night-body {
  position: absolute;
  width: 100%;
  height: 100%;
  top: 0;
  left: 0;
  border-radius: 28px;
  background: linear-gradient(
    180deg,
    rgba(0, 65, 91, 1) 0%,
    rgba(2, 127, 255, 1) 100%
  );
}

.android-medium .cobalt-field {
  position: absolute;
  width: 142.47%;
  height: 133.05%;
  top: -30.73%;
  left: -16.34%;
  border-radius: 167.4px / 168.31px;
  transform: rotate(-10.2deg);
  filter: blur(33.9px);
  background: radial-gradient(
    50% 50% at 50% 50%,
    rgba(0, 39, 159, 0.54) 8%,
    rgba(0, 39, 159, 0) 100%
  );
}

.android-medium .blue-glow-upper-left {
  position: absolute;
  width: 59.00%;
  height: 43.68%;
  top: -11.74%;
  left: -10.70%;
  border-radius: 69.33px / 55.25px;
  transform: rotate(3.78deg);
  filter: blur(15.75px);
  background: radial-gradient(
    50% 50% at 50% 50%,
    rgba(0, 46, 86, 0.76) 7%,
    rgba(0, 46, 86, 0) 100%
  );
}

.android-medium .shadow-veil-upper {
  width: 98.18%;
  height: 63.15%;
  top: -18.98%;
  left: 0;
  border-radius: 115.37px / 79.89px;
  transform: rotate(5.81deg);
  background: radial-gradient(
    50% 50% at 50% 50%,
    rgba(2, 15, 32, 0.94) 11%,
    rgba(2, 15, 32, 0) 100%
  );
  position: absolute;
  filter: blur(21.75px);
}

.android-medium .div {
  width: 79.36%;
  height: 54.27%;
  top: -13.03%;
  left: 43.02%;
  border-radius: 93.25px / 68.65px;
  transform: rotate(-7.98deg);
  background: radial-gradient(
    50% 50% at 50% 50%,
    rgba(0, 9, 62, 0.89) 14%,
    rgba(0, 9, 62, 0) 100%
  );
  position: absolute;
  filter: blur(21.75px);
}

.android-medium .shadow-veil-middle {
  position: absolute;
  width: 76.73%;
  height: 97.39%;
  top: -7.10%;
  left: -22.26%;
  border-radius: 90.15px / 123.2px;
  transform: rotate(11.64deg);
  filter: blur(22.2px);
  background: radial-gradient(
    50% 50% at 50% 50%,
    rgba(0, 0, 29, 0.96) 18%,
    rgba(0, 0, 29, 0) 100%
  );
}

.android-medium .shadow-veil-upper-2 {
  position: absolute;
  width: 95.66%;
  height: 66.92%;
  top: 0;
  left: 0;
  border-radius: 112.4px / 84.65px;
  transform: rotate(11.34deg);
  filter: blur(18px);
  background: radial-gradient(
    50% 50% at 50% 50%,
    rgba(0, 0, 29, 1) 36%,
    rgba(0, 0, 29, 0) 100%
  );
}

.android-medium .cobalt-glow-middle {
  position: absolute;
  width: 118.95%;
  height: 52.64%;
  top: 16.38%;
  left: 32.03%;
  border-radius: 139.76px / 66.59px;
  transform: rotate(0.11deg);
  filter: blur(21.6px);
  background: radial-gradient(
    50% 50% at 50% 50%,
    rgba(10, 51, 203, 0.92) 10%,
    rgba(10, 51, 203, 0) 100%
  );
}

.android-medium .cobalt-glow-middle-2 {
  position: absolute;
  width: 85.92%;
  height: 49.13%;
  top: 40.94%;
  left: -37.06%;
  border-radius: 100.95px / 62.15px;
  transform: rotate(-12.59deg);
  filter: blur(24px);
  background: radial-gradient(
    50% 50% at 50% 50%,
    rgba(0, 19, 121, 0.94) 13%,
    rgba(0, 19, 121, 0) 100%
  );
}

.android-medium .blue-glow-centre {
  position: absolute;
  width: 88.00%;
  height: 65.91%;
  top: 31.15%;
  left: 8.60%;
  border-radius: 103.4px / 83.37px;
  transform: rotate(-0.54deg);
  filter: blur(22.65px);
  background: radial-gradient(
    50% 50% at 50% 50%,
    rgba(16, 101, 206, 0.89) 0%,
    rgba(16, 101, 206, 0) 100%
  );
}

.android-medium .blue-glow-middle {
  position: absolute;
  width: 76.89%;
  height: 62.16%;
  top: 32.22%;
  left: 49.45%;
  border-radius: 90.35px / 78.64px;
  transform: rotate(3.19deg);
  filter: blur(21px);
  background: radial-gradient(
    50% 50% at 50% 50%,
    rgba(41, 164, 255, 1) 20%,
    rgba(41, 164, 255, 0) 100%
  );
}

.android-medium .blue-glow-lower-left {
  position: absolute;
  width: 90.01%;
  height: 63.52%;
  top: 55.24%;
  left: -28.80%;
  border-radius: 105.76px / 80.35px;
  transform: rotate(-15.09deg);
  filter: blur(24.15px);
  background: radial-gradient(
    50% 50% at 50% 50%,
    rgba(2, 103, 255, 0.86) 13%,
    rgba(2, 103, 255, 0) 100%
  );
}

.android-medium .blue-glow-lower {
  position: absolute;
  width: 88.61%;
  height: 44.40%;
  top: 73.30%;
  left: 9.40%;
  border-radius: 104.11px / 56.17px;
  transform: rotate(-0.25deg);
  filter: blur(14.25px);
  background: radial-gradient(
    50% 50% at 50% 50%,
    rgba(0, 43, 139, 1) 23%,
    rgba(0, 43, 139, 0) 100%
  );
}

.android-medium .blue-glow-lower-2 {
  position: absolute;
  width: 60.77%;
  height: 62.66%;
  top: 55.27%;
  left: 60.42%;
  border-radius: 71.4px / 79.27px;
  transform: rotate(4.75deg);
  filter: blur(16.8px);
  background: radial-gradient(
    50% 50% at 50% 50%,
    rgba(112, 182, 222, 0.94) 24%,
    rgba(112, 182, 222, 0) 100%
  );
}

.android-medium .pale-cyan-glow-lower {
  position: absolute;
  width: 27.72%;
  height: 58.49%;
  top: 55.65%;
  left: 84.04%;
  border-radius: 32.57px / 73.99px;
  transform: rotate(-1.78deg);
  filter: blur(7.35px);
  background: radial-gradient(
    50% 50% at 50% 50%,
    rgba(202, 254, 255, 0.87) 21%,
    rgba(202, 254, 255, 0) 100%
  );
}

.android-medium .shadow-veil-lower {
  position: absolute;
  width: 29.30%;
  height: 36.42%;
  top: 73.69%;
  left: 52.45%;
  border-radius: 34.43px / 46.08px;
  transform: rotate(-3.58deg);
  filter: blur(20.25px);
  background: radial-gradient(
    50% 50% at 50% 50%,
    rgba(0, 39, 46, 0.98) 24%,
    rgba(0, 39, 46, 0) 100%
  );
}

.android-medium .blue-glow-middle-2 {
  position: absolute;
  width: 16.95%;
  height: 49.40%;
  top: 34.70%;
  left: 90.83%;
  border-radius: 19.91px / 62.49px;
  transform: rotate(9.9deg);
  filter: blur(21.75px);
  background: radial-gradient(
    50% 50% at 50% 50%,
    rgba(48, 195, 255, 0.61) 22%,
    rgba(48, 195, 255, 0) 100%
  );
}

.android-medium .img {
  position: absolute;
  width: 100%;
  height: 100%;
  top: 0;
  left: 0;
}

.android-medium .blue-glow-upper-left-2 {
  position: absolute;
  width: 17.88%;
  height: 47.82%;
  top: -30.21%;
  left: -5.14%;
  border-radius: 21.01px / 60.5px;
  transform: rotate(0.76deg);
  filter: blur(8.7px);
  background: radial-gradient(
    50% 50% at 50% 50%,
    rgba(17, 74, 147, 0.93) 14%,
    rgba(17, 74, 147, 0) 100%
  );
}

.android-medium .surface-edge {
  position: absolute;
  width: 100.52%;
  height: 100.54%;
  top: 0;
  left: 0;
  border-radius: 27.5px;
  border: 1px solid;
  border-color: transparent;
}

.android-medium .building-blocks {
  position: absolute;
  width: 78.72%;
  height: 60.47%;
  top: 17.79%;
  left: 9.36%;
  background-color: #ffffff;
  border-radius: 500px;
}

.android-medium .hour {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 0;
  left: 40.62%;
}

.android-medium .container {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  position: relative;
  flex: 0 0 auto;
  margin-top: -9.66px;
  margin-bottom: -9.66px;
  margin-left: -6.66px;
  margin-right: -6.66px;
}

.android-medium .state-layer {
  display: flex;
  flex-direction: column;
  width: 48px;
  height: 48px;
  align-items: center;
  justify-content: center;
  gap: 10px;
  position: relative;
}

.android-medium .text-wrapper {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  width: fit-content;
  font-family: var(--m3-body-large-font-family);
  font-weight: var(--m3-body-large-font-weight);
  color: #1d1b20;
  font-size: var(--m3-body-large-font-size);
  text-align: center;
  letter-spacing: var(--m3-body-large-letter-spacing);
  line-height: var(--m3-body-large-line-height);
  white-space: nowrap;
  font-style: var(--m3-body-large-font-style);
}

.android-medium .container-wrapper {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 6.25%;
  left: 21.09%;
}

.android-medium .div-wrapper {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 21.09%;
  left: 6.25%;
}

.android-medium .hour-2 {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 40.62%;
  left: 0;
}

.android-medium .hour-3 {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 60.16%;
  left: 6.25%;
}

.android-medium .hour-4 {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 75.00%;
  left: 21.09%;
}

.android-medium .line {
  position: absolute;
  width: 58.33%;
  height: 235.30%;
  top: -135.30%;
  left: 41.67%;
}

.android-medium .state-layer-wrapper {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  position: relative;
  flex: 0 0 auto;
  margin-top: -9.66px;
  margin-bottom: -9.66px;
  margin-left: -6.66px;
  margin-right: -6.66px;
  background-color: #6750a4;
  border-radius: 100px;
  overflow: hidden;
}

.android-medium .hour-5 {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  width: fit-content;
  font-family: var(--m3-body-large-font-family);
  font-weight: var(--m3-body-large-font-weight);
  color: #ffffff;
  font-size: var(--m3-body-large-font-size);
  text-align: center;
  letter-spacing: var(--m3-body-large-letter-spacing);
  line-height: var(--m3-body-large-line-height);
  white-space: nowrap;
  font-style: var(--m3-body-large-font-style);
}

.android-medium .hour-6 {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 80.47%;
  left: 40.62%;
}

.android-medium .hour-7 {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 75.00%;
  left: 60.16%;
}

.android-medium .hour-8 {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 60.16%;
  left: 75.00%;
}

.android-medium .hour-9 {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 40.62%;
  left: 80.47%;
}

.android-medium .hour-10 {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 21.09%;
  left: 75.00%;
}

.android-medium .hour-11 {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 6.25%;
  left: 60.16%;
}

.android-medium .center-ellipse {
  position: absolute;
  width: 2.58%;
  height: 3.78%;
  top: 48.11%;
  left: 48.71%;
  background-color: #6750a4;
  border-radius: 2.39px / 2.89px;
  border: 1px solid;
  transform: rotate(-90deg);
}

.android-medium .clockface {
  position: absolute;
  top: 166px;
  left: 7px;
  width: var(--dimensions-app-icon-title-offset);
  height: 376px;
  overflow: hidden;
}

.android-medium .ellipse {
  position: absolute;
  top: 24px;
  left: 24px;
  width: 352px;
  height: 352px;
  background-color: #ffffff;
  border-radius: 176px;
  border: 2px solid;
  border-color: #191919;
}

.android-medium .hour-ticks {
  position: absolute;
  top: 33px;
  left: 33px;
  width: 334px;
  height: 334px;
}

.android-medium .minute-ticks {
  position: absolute;
  top: 34px;
  left: 34px;
  width: 333px;
  height: 333px;
}

.android-medium .text-wrapper-2 {
  position: absolute;
  top: 81px;
  left: 253px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #191919;
  font-size: 26px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-medium .text-wrapper-3 {
  top: 125px;
  left: 295px;
  position: absolute;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #191919;
  font-size: 26px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-medium .text-wrapper-4 {
  top: 184px;
  left: 311px;
  position: absolute;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #191919;
  font-size: 26px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-medium .text-wrapper-5 {
  top: 244px;
  left: 295px;
  position: absolute;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #191919;
  font-size: 26px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-medium .text-wrapper-6 {
  top: 288px;
  left: 251px;
  position: absolute;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #191919;
  font-size: 26px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-medium .text-wrapper-7 {
  top: 304px;
  left: 191px;
  position: absolute;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #191919;
  font-size: 26px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-medium .text-wrapper-8 {
  top: 288px;
  left: 132px;
  position: absolute;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #191919;
  font-size: 26px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-medium .text-wrapper-9 {
  top: 244px;
  left: 87px;
  position: absolute;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #191919;
  font-size: 26px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-medium .text-wrapper-10 {
  top: 184px;
  left: 71px;
  position: absolute;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #191919;
  font-size: 26px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-medium .text-wrapper-11 {
  top: 125px;
  left: 81px;
  position: absolute;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #191919;
  font-size: 26px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-medium .text-wrapper-12 {
  top: 81px;
  left: 127px;
  position: absolute;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #191919;
  font-size: 26px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-medium .text-wrapper-13 {
  top: 65px;
  left: 185px;
  position: absolute;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #191919;
  font-size: 26px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-medium .hour-hand {
  position: absolute;
  top: 150px;
  left: 128px;
  width: 83px;
  height: 58px;
}

.android-medium .minute-hand {
  position: absolute;
  top: 137px;
  left: 184px;
  width: 126px;
  height: 73px;
}

.android-medium .ellipse-2 {
  position: absolute;
  top: 193px;
  left: 193px;
  width: 14px;
  height: 14px;
  background-color: #191919;
  border-radius: 7px;
}

.android-medium .eye-catching-button {
  display: flex;
  width: 240px;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 686px;
  left: 242px;
}

.android-medium .button {
  all: unset;
  box-sizing: border-box;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  padding: 18px 24px;
  position: relative;
  flex: 0 0 auto;
  background-color: #686de0;
  border-radius: 10px;
  overflow: hidden;
  box-shadow:
    inset 0px -1px 1px 1px #3322aa40,
    inset 0px 1px 1px 1px #ffffff40,
    inset 0px 0px 0px 1px #4834d4,
    0px 1px 2px #130d3d40;
}

.android-medium .start-your-free {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Lato-Bold", Helvetica;
  font-weight: 700;
  color: #ffffff;
  font-size: 14px;
  letter-spacing: 0;
  line-height: 14px;
  white-space: nowrap;
}

Android Medium - 2
index.html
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
<div class="android-medium" ><img class="image" src="img/image-2.png" />
<div class="eye-catching-button" ><button class="button" ><div class="start-your-free" >RESGITRATION AVAILABLE</div></button></div>
<div class="building-blocks" ><div class="hour" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >24</div></div></div></div>
<div class="container-wrapper" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >23</div></div></div></div>
<div class="div-wrapper" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >22</div></div></div></div>
<div class="div" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >21</div></div></div></div>
<div class="hour-2" ><div class="hour-line" ><img class="line" src="img/line.svg" /></div>
<div class="state-layer-wrapper" ><div class="state-layer" ><div class="hour-3" >20</div></div></div></div>
<div class="hour-4" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >19</div></div></div></div>
<div class="hour-5" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >18</div></div></div></div>
<div class="hour-6" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >17</div></div></div></div>
<div class="hour-7" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >16</div></div></div></div>
<div class="hour-8" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >15</div></div></div></div>
<div class="hour-9" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >14</div></div></div></div>
<div class="hour-10" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >13</div></div></div></div>
<div class="hour-11" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >00</div></div></div></div>
<div class="hour-12" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >11</div></div></div></div>
<div class="hour-13" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >10</div></div></div></div>
<div class="hour-14" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >9</div></div></div></div>
<div class="hour-15" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >8</div></div></div></div>
<div class="hour-16" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >7</div></div></div></div>
<div class="hour-17" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >6</div></div></div></div>
<div class="hour-18" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >5</div></div></div></div>
<div class="hour-19" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >4</div></div></div></div>
<div class="hour-20" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >3</div></div></div></div>
<div class="hour-21" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >2</div></div></div></div>
<div class="hour-22" ><div class="container" ><div class="state-layer" ><div class="text-wrapper" >1</div></div></div></div>
<div class="center-ellipse" ></div></div></div>
</body>
</html>

global.css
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
/* @FONTWARNING[{"type": "restricted", "family": "Lato-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Lato-Bold";
  src: local("Lato-Bold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Roboto", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Roboto";
  src: local("Roboto");
}

style.css
.android-medium {
  background-color: #ffffff;
  width: 100%;
  min-width: 700px;
  min-height: 840px;
  position: relative;
}

.android-medium .image {
  position: absolute;
  top: 0;
  left: 0;
  width: 700px;
  height: 840px;
  aspect-ratio: 0.5;
  object-fit: cover;
}

.android-medium .eye-catching-button {
  display: flex;
  width: 467px;
  height: 131px;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 85px;
  left: 67px;
}

.android-medium .button {
  all: unset;
  box-sizing: border-box;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  padding: 18px 24px;
  position: relative;
  flex: 0 0 auto;
  background-color: #686de0;
  border-radius: 10px;
  overflow: hidden;
  box-shadow:
    inset 0px -1px 1px 1px #3322aa40,
    inset 0px 1px 1px 1px #ffffff40,
    inset 0px 0px 0px 1px #4834d4,
    0px 1px 2px #130d3d40;
}

.android-medium .start-your-free {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Lato-Bold", Helvetica;
  font-weight: 700;
  color: #ffffff;
  font-size: 14px;
  letter-spacing: 0;
  line-height: 14px;
  white-space: nowrap;
}

.android-medium .building-blocks {
  position: absolute;
  top: 613px;
  left: 37px;
  width: 215px;
  height: 202px;
  background-color: #ffffff;
  border-radius: 500px;
}

.android-medium .hour {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 11.72%;
  left: 40.62%;
}

.android-medium .container {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  position: relative;
  flex: 0 0 auto;
  margin-top: -5.06px;
  margin-bottom: -5.06px;
  margin-left: -3.84px;
  margin-right: -3.84px;
}

.android-medium .state-layer {
  display: flex;
  flex-direction: column;
  width: 48px;
  height: 48px;
  align-items: center;
  justify-content: center;
  gap: 10px;
  position: relative;
}

.android-medium .text-wrapper {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  width: fit-content;
  font-family: var(--m3-body-large-font-family);
  font-weight: var(--m3-body-large-font-weight);
  color: #1d1b20;
  font-size: var(--m3-body-large-font-size);
  text-align: center;
  letter-spacing: var(--m3-body-large-letter-spacing);
  line-height: var(--m3-body-large-line-height);
  white-space: nowrap;
  font-style: var(--m3-body-large-font-style);
}

.android-medium .container-wrapper {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 15.62%;
  left: 27.34%;
}

.android-medium .div-wrapper {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 25.78%;
  left: 16.02%;
}

.android-medium .div {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 40.62%;
  left: 11.72%;
}

.android-medium .hour-2 {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 55.08%;
  left: 16.02%;
}

.android-medium .hour-line {
  position: absolute;
  width: 100%;
  height: 100%;
  top: 0;
  left: 0;
}

.android-medium .line {
  position: absolute;
  width: 50.00%;
  height: 131.25%;
  top: -31.25%;
  left: 50.00%;
}

.android-medium .state-layer-wrapper {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  position: relative;
  flex: 0 0 auto;
  margin-top: -5.06px;
  margin-bottom: -5.06px;
  margin-left: -3.84px;
  margin-right: -3.84px;
  background-color: #6750a4;
  border-radius: 100px;
  overflow: hidden;
}

.android-medium .hour-3 {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  width: fit-content;
  font-family: var(--m3-body-large-font-family);
  font-weight: var(--m3-body-large-font-weight);
  color: #ffffff;
  font-size: var(--m3-body-large-font-size);
  text-align: center;
  letter-spacing: var(--m3-body-large-letter-spacing);
  line-height: var(--m3-body-large-line-height);
  white-space: nowrap;
  font-style: var(--m3-body-large-font-style);
}

.android-medium .hour-4 {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 64.84%;
  left: 27.34%;
}

.android-medium .hour-5 {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 69.53%;
  left: 40.62%;
}

.android-medium .hour-6 {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 64.84%;
  left: 55.47%;
}

.android-medium .hour-7 {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 55.08%;
  left: 67.19%;
}

.android-medium .hour-8 {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 40.62%;
  left: 69.14%;
}

.android-medium .hour-9 {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 25.78%;
  left: 65.62%;
}

.android-medium .hour-10 {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 15.62%;
  left: 55.08%;
}

.android-medium .hour-11 {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 0;
  left: 40.62%;
}

.android-medium .hour-12 {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 6.25%;
  left: 21.09%;
}

.android-medium .hour-13 {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 21.09%;
  left: 6.25%;
}

.android-medium .hour-14 {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 40.62%;
  left: 0;
}

.android-medium .hour-15 {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 60.16%;
  left: 6.25%;
}

.android-medium .hour-16 {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 75.00%;
  left: 21.09%;
}

.android-medium .hour-17 {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 80.47%;
  left: 40.62%;
}

.android-medium .hour-18 {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 75.00%;
  left: 60.16%;
}

.android-medium .hour-19 {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 60.16%;
  left: 75.00%;
}

.android-medium .hour-20 {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 40.62%;
  left: 80.47%;
}

.android-medium .hour-21 {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 21.09%;
  left: 75.00%;
}

.android-medium .hour-22 {
  display: flex;
  width: 18.75%;
  height: 18.75%;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 6.25%;
  left: 60.16%;
}

.android-medium .center-ellipse {
  position: absolute;
  width: 2.94%;
  height: 3.33%;
  top: 48.34%;
  left: 48.53%;
  background-color: #6750a4;
  border-radius: 3.16px / 3.36px;
  border: 1px solid;
  transform: rotate(-90deg);
}

Android Medium - 3
index.css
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
<div class="android-medium" ><img class="image" src="img/image-3.png" />
<div class="text" ></div>
<div class="eye-catching-button" ><div class="button" ><p class="start-your-free" >START YOUR FREE TRAIL NOW</p></div></div></div>
</body>
</html>

global.css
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
/* @FONTWARNING[{"type": "restricted", "family": "Inter", "weight": "600", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter";
  src: local("Inter");
}
/* @FONTWARNING[{"type": "restricted", "family": "Lato-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Lato-Bold";
  src: local("Lato-Bold");
}
style.css
.android-medium {
  background-color: #ffffff;
  width: 100%;
  min-width: 700px;
  min-height: 840px;
  position: relative;
}

.android-medium .image {
  position: absolute;
  top: 0;
  left: 0;
  width: 700px;
  height: 840px;
  aspect-ratio: 0.68;
  object-fit: cover;
}

.android-medium .text {
  position: absolute;
  top: 489px;
  left: 292px;
  height: 22px;
  display: flex;
  align-items: center;
  font-family: var(--body-strong-font-family);
  font-weight: var(--body-strong-font-weight);
  color: #ffffff;
  font-size: var(--body-strong-font-size);
  letter-spacing: var(--body-strong-letter-spacing);
  line-height: var(--body-strong-line-height);
  white-space: nowrap;
  font-style: var(--body-strong-font-style);
}

.android-medium .eye-catching-button {
  display: flex;
  width: 476px;
  height: 353px;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 389px;
  left: 110px;
}

.android-medium .button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  padding: 18px 24px;
  position: relative;
  flex: 0 0 auto;
  background-color: #686de0;
  border-radius: 10px;
  overflow: hidden;
  box-shadow:
    inset 0px -1px 1px 1px #3322aa40,
    inset 0px 1px 1px 1px #ffffff40,
    inset 0px 0px 0px 1px #4834d4,
    0px 1px 2px #130d3d40;
}

.android-medium .start-your-free {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Lato-Bold", Helvetica;
  font-weight: 700;
  color: #ffffff;
  font-size: 14px;
  letter-spacing: 0;
  line-height: 14px;
  white-space: nowrap;
}
Android Medium - 4
index.html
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
<div class="android-medium" ><img class="image" src="img/image-4.png" />
<div class="eye-catching-button" ><div class="button" ><p class="start-your-free" >WELCOME TO OUR REGISTRATION PAGE</p></div></div>
<div class="standard-button" ><div class="div" ><div class="content" ><div class="state-layer" ><img class="icon" src="img/icon.svg" /></div></div>
<img class="img" src="img/icon.png" /></div>
<div class="button-2" ><div class="content" ><div class="state-layer" ><img class="icon" src="img/icon.svg" /></div></div>
<img class="img" src="img/image.png" /></div>
<div class="button-2" ><div class="content" ><div class="state-layer" ><img class="icon" src="img/icon.svg" /></div></div>
<img class="img" src="img/icon-3.png" /></div>
<div class="button-3" ><div class="content" ><div class="state-layer" ><img class="icon" src="img/icon.svg" /></div></div>
<img class="img" src="img/icon-2.png" /></div></div></div>
</body>
</html>
global.css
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
/* @FONTWARNING[{"type": "restricted", "family": "Lato-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Lato-Bold";
  src: local("Lato-Bold");
}

style.css
.android-medium {
  background-color: #ffffff;
  width: 100%;
  min-width: 700px;
  min-height: 840px;
  position: relative;
}

.android-medium .image {
  position: absolute;
  top: 0;
  left: 0;
  width: 700px;
  height: 840px;
  aspect-ratio: 0.56;
  object-fit: cover;
}

.android-medium .eye-catching-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 226px;
  left: 191px;
}

.android-medium .button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  padding: 18px 24px;
  position: relative;
  flex: 0 0 auto;
  background-color: #686de0;
  border-radius: 10px;
  overflow: hidden;
  box-shadow:
    inset 0px -1px 1px 1px #3322aa40,
    inset 0px 1px 1px 1px #ffffff40,
    inset 0px 0px 0px 1px #4834d4,
    0px 1px 2px #130d3d40;
}

.android-medium .start-your-free {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Lato-Bold", Helvetica;
  font-weight: 700;
  color: #ffffff;
  font-size: 14px;
  letter-spacing: 0;
  line-height: 14px;
  white-space: nowrap;
}

.android-medium .standard-button {
  display: flex;
  width: 227px;
  height: 46px;
  align-items: center;
  justify-content: center;
  gap: 18px;
  padding: 0px 9px;
  position: absolute;
  top: 287px;
  left: 234px;
}

.android-medium .div {
  margin-left: -2.5px;
  display: inline-flex;
  height: 48px;
  align-items: center;
  justify-content: center;
  position: relative;
  flex: 0 0 auto;
  margin-top: -1px;
  margin-bottom: -1px;
}

.android-medium .content {
  display: flex;
  flex-direction: column;
  width: 40px;
  align-items: center;
  justify-content: center;
  position: relative;
  background-color: #f3edf7;
  border-radius: 100px;
  overflow: hidden;
}

.android-medium .state-layer {
  display: flex;
  height: 32px;
  align-items: center;
  justify-content: center;
  position: relative;
  align-self: stretch;
  width: 100%;
}

.android-medium .icon {
  position: relative;
  width: 20px;
  height: 20px;
}

.android-medium .img {
  position: absolute;
  top: calc(50.00% - 12px);
  left: calc(50.00% - 12px);
  width: 24px;
  height: 24px;
}

.android-medium .button-2 {
  display: inline-flex;
  height: 48px;
  align-items: center;
  justify-content: center;
  position: relative;
  flex: 0 0 auto;
  margin-top: -1px;
  margin-bottom: -1px;
}

.android-medium .button-3 {
  margin-right: -2.5px;
  display: inline-flex;
  height: 48px;
  align-items: center;
  justify-content: center;
  position: relative;
  flex: 0 0 auto;
  margin-top: -1px;
  margin-bottom: -1px;
}


```

## OUTPUT:

<img width="1183" height="677" alt="Screenshot 2026-12-18 125808" src="https://github.com/user-attachments/assets/503ca6fa-381d-490a-b109-77fb6d3b1de0" />



## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
