# Ex09 Event Registration Web Application
## Date: 05-12-2026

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
Home page

<div style="width: 402px; height: 874px; position: relative; background: #2B0000; font-family: Inter, sans-serif;">
  <img style="width: 402px; height: 75px; left: 0px; top: 0px; position: absolute;" src="banner.png" />
  <div style="left: 24px; top: 105px; position: absolute; color: white; font-size: 36px; font-weight: 500;">TECHNOVA<br/>’27</div>
  <div style="left: 24px; top: 215px; position: absolute; color: #18D624; font-size: 13px; font-weight: 700;">NATIONAL TECHNICAL SYMPOSIUM</div>
  <div style="width: 340px; left: 24px; top: 242px; position: absolute; color: #3B5BFF; font-size: 13px;">One day for makers, designer, and future engineers.<br/>Bring a question. Leave with something built</div>
  <div style="left: 24px; top: 282px; position: absolute; color: #D99B26; font-size: 8px; font-weight: 700;">IDEAS - DESIGN - ENGINEERING</div>
  
  <div style="width: 130px; height: 30px; left: 136px; top: 318px; position: absolute; background: #9E1B1B; border-radius: 15px;"></div>
  <div style="left: 152px; top: 325px; position: absolute; color: #111; font-size: 12px; font-weight: 700;">REGISTER NOW</div>

  <div style="width: 270px; height: 185px; left: 66px; top: 385px; position: absolute; background: #0015B8; border-radius: 16px;"></div>
  <div style="left: 92px; top: 408px; position: absolute; color: #DCE3FF; font-size: 9px;">SAVEETHA - PRESENTS</div>
  <div style="left: 92px; top: 432px; position: absolute; color: white; font-size: 22px; font-weight: 700;">BUILD THE<br/>NEXT MOVE.</div>
  <div style="left: 92px; top: 512px; position: absolute; color: #FFD000; font-size: 26px; font-weight: 700;">2027</div>

  <div style="width: 155px; height: 52px; left: 40px; top: 615px; position: absolute; background: #E6E6E6; border-radius: 14px;"></div>
  <div style="left: 55px; top: 625px; position: absolute; color: #555; font-size: 8px;">DATE</div>
  <div style="left: 55px; top: 638px; position: absolute; color: #111; font-size: 12px; font-weight: 700;">20 March 2027</div>

  <div style="width: 155px; height: 52px; left: 207px; top: 615px; position: absolute; background: #E6E6E6; border-radius: 14px;"></div>
  <div style="left: 222px; top: 625px; position: absolute; color: #555; font-size: 8px;">VENUE</div>
  <div style="left: 222px; top: 638px; position: absolute; color: #111; font-size: 12px; font-weight: 700;">Saveetha campus</div>

  <div style="width: 322px; height: 56px; left: 40px; top: 685px; position: absolute; background: #E6E6E6; border-radius: 14px;"></div>
  <div style="left: 132px; top: 698px; position: absolute; color: #111; font-size: 13px; font-weight: 700;">ROBOTICS CHALLENGE</div>
  <div style="left: 112px; top: 718px; position: absolute; color: #333; font-size: 9px;">Design, wire, and test a machine that moves.</div>
</div>

// Frame: iPhone 17 - 1
width: 402px;
height: 874px;
position: relative;
background: #2B0000;
font-family: Inter, sans-serif;

// Banner Image
width: 402px;
height: 75px;
left: 0px;
top: 0px;
position: absolute;

// TECHNOVA ’27
left: 24px;
top: 105px;
position: absolute;
color: #FFFFFF;
font-size: 36px;
font-weight: 500;
line-height: 40px;

// NATIONAL TECHNICAL SYMPOSIUM
left: 24px;
top: 215px;
position: absolute;
color: #18D624;
font-size: 13px;
font-weight: 700;

// Hero Description
width: 340px;
left: 24px;
top: 242px;
position: absolute;
color: #3B5BFF;
font-size: 13px;
line-height: 18px;

// IDEAS - DESIGN - ENGINEERING
left: 24px;
top: 282px;
position: absolute;
color: #D99B26;
font-size: 8px;
font-weight: 700;

// REGISTER NOW Button Pill
width: 130px;
height: 30px;
left: 136px;
top: 318px;
position: absolute;
background: #9E1B1B;
border-radius: 15px;

// REGISTER NOW Text
left: 152px;
top: 325px;
position: absolute;
color: #111111;
font-size: 12px;
font-weight: 700;

// Promo Card (BUILD THE NEXT MOVE. 2027)
width: 270px;
height: 185px;
left: 66px;
top: 385px;
position: absolute;
background: #0015B8;
border-radius: 16px;

// SAVEETHA - PRESENTS
left: 92px;
top: 408px;
position: absolute;
color: #DCE3FF;
font-size: 9px;

// BUILD THE NEXT MOVE.
left: 92px;
top: 432px;
position: absolute;
color: #FFFFFF;
font-size: 22px;
font-weight: 700;
line-height: 26px;

// 2027
left: 92px;
top: 512px;
position: absolute;
color: #FFD000;
font-size: 26px;
font-weight: 700;

// DATE Card
width: 155px;
height: 52px;
left: 40px;
top: 615px;
position: absolute;
background: #E6E6E6;
border-radius: 14px;

// DATE Value (20 March 2027)
left: 55px;
top: 638px;
position: absolute;
color: #111111;
font-size: 12px;
font-weight: 700;

// VENUE Card
width: 155px;
height: 52px;
left: 207px;
top: 615px;
position: absolute;
background: #E6E6E6;
border-radius: 14px;

// VENUE Value (Saveetha campus)
left: 222px;
top: 638px;
position: absolute;
color: #111111;
font-size: 12px;
font-weight: 700;

// ROBOTICS CHALLENGE Card
width: 322px;
height: 56px;
left: 40px;
top: 685px;
position: absolute;
background: #E6E6E6;
border-radius: 14px;

// ROBOTICS CHALLENGE Title
left: 132px;
top: 698px;
position: absolute;
color: #111111;
font-size: 13px;
font-weight: 700;

// ROBOTICS CHALLENGE Subtitle
left: 112px;
top: 718px;
position: absolute;
color: #333333;
font-size: 9px;

Page 2

<div style="width: 402px; height: 874px; position: relative; background: #2B0000; font-family: Inter, sans-serif;">
  <img style="width: 402px; height: 75px; left: 0px; top: 0px; position: absolute;" src="banner.png" />
  <div style="width: 310px; height: 540px; left: 46px; top: 140px; position: absolute; background: #E5E5E5; border-radius: 24px;"></div>
  
  <div style="left: 118px; top: 175px; position: absolute; color: #111; font-size: 20px; font-weight: 500;">YOUR DETAILS</div>

  <div style="left: 72px; top: 225px; position: absolute; color: #222; font-size: 10px; font-weight: 700;">FULL NAME</div>
  <div style="width: 258px; height: 32px; left: 72px; top: 245px; position: absolute; border: 1px solid #999; border-radius: 16px;"></div>
  <div style="left: 165px; top: 254px; position: absolute; color: #666; font-size: 11px;">Your Name</div>

  <div style="left: 72px; top: 295px; position: absolute; color: #222; font-size: 10px; font-weight: 700;">EMAIL</div>
  <div style="width: 258px; height: 32px; left: 72px; top: 315px; position: absolute; border: 1px solid #999; border-radius: 16px;"></div>
  <div style="left: 155px; top: 324px; position: absolute; color: #666; font-size: 11px;">abc@gmail.com</div>

  <div style="left: 72px; top: 365px; position: absolute; color: #222; font-size: 10px; font-weight: 700;">DEPARTMENT</div>
  <div style="width: 258px; height: 32px; left: 72px; top: 385px; position: absolute; border: 1px solid #999; border-radius: 16px;"></div>
  <div style="left: 138px; top: 394px; position: absolute; color: #666; font-size: 11px;">Choose your department</div>

  <div style="left: 72px; top: 435px; position: absolute; color: #222; font-size: 10px; font-weight: 700;">YEAR OF STUDY</div>
  <div style="width: 258px; height: 32px; left: 72px; top: 455px; position: absolute; border: 1px solid #999; border-radius: 16px;"></div>
  <div style="left: 172px; top: 464px; position: absolute; color: #666; font-size: 11px;">Select year</div>

  <div style="width: 12px; height: 12px; left: 78px; top: 512px; position: absolute; border: 1px solid #111;"></div>
  <div style="width: 230px; left: 98px; top: 510px; position: absolute; color: #222; font-size: 10px;">I confirm that my details are correct and agree to receive event updates.</div>

  <div style="width: 150px; height: 36px; left: 126px; top: 575px; position: absolute; background: #09D614; border-radius: 18px;"></div>
  <div style="left: 175px; top: 586px; position: absolute; color: #111; font-size: 12px; font-weight: 700;">SUBMIT</div>
</div>

// Frame: iPhone 17 - 2
width: 402px;
height: 874px;
position: relative;
background: #2B0000;
font-family: Inter, sans-serif;

// Banner Image
width: 402px;
height: 75px;
left: 0px;
top: 0px;
position: absolute;

// Form Card Container
width: 310px;
height: 540px;
left: 46px;
top: 140px;
position: absolute;
background: #E5E5E5;
border-radius: 24px;

// YOUR DETAILS Heading
left: 118px;
top: 175px;
position: absolute;
color: #111111;
font-size: 20px;
font-weight: 500;

// FULL NAME Label & Input
left: 72px;
top: 225px;
position: absolute;
color: #222222;
font-size: 10px;
font-weight: 700;

width: 258px;
height: 32px;
left: 72px;
top: 245px;
position: absolute;
border: 1px solid #999999;
border-radius: 16px;

// EMAIL Label & Input
left: 72px;
top: 295px;
position: absolute;
color: #222222;
font-size: 10px;
font-weight: 700;

width: 258px;
height: 32px;
left: 72px;
top: 315px;
position: absolute;
border: 1px solid #999999;
border-radius: 16px;

// DEPARTMENT Label & Input
left: 72px;
top: 365px;
position: absolute;
color: #222222;
font-size: 10px;
font-weight: 700;

width: 258px;
height: 32px;
left: 72px;
top: 385px;
position: absolute;
border: 1px solid #999999;
border-radius: 16px;

// YEAR OF STUDY Label & Input
left: 72px;
top: 435px;
position: absolute;
color: #222222;
font-size: 10px;
font-weight: 700;

width: 258px;
height: 32px;
left: 72px;
top: 455px;
position: absolute;
border: 1px solid #999999;
border-radius: 16px;

// Confirmation Checkbox & Text
width: 12px;
height: 12px;
left: 78px;
top: 512px;
position: absolute;
border: 1px solid #111111;

width: 230px;
left: 98px;
top: 510px;
position: absolute;
color: #222222;
font-size: 10px;
line-height: 13px;

// SUBMIT Button
width: 150px;
height: 36px;
left: 126px;
top: 575px;
position: absolute;
background: #09D614;
border-radius: 18px;

// SUBMIT Text
left: 175px;
top: 586px;
position: absolute;
color: #111111;
font-size: 12px;
font-weight: 700;

page 3

<div style="width: 402px; height: 874px; position: relative; background: #2B0000; font-family: Inter, sans-serif;">
  <img style="width: 402px; height: 75px; left: 0px; top: 0px; position: absolute;" src="banner.png" />
  <div style="width: 310px; height: 540px; left: 46px; top: 140px; position: absolute; background: #E5E5E5; border-radius: 24px;"></div>

  <div style="left: 98px; top: 172px; position: absolute; color: #09C912; font-size: 15px; font-weight: 700;">REGISTRATION COMPLETE</div>
  <div style="width: 48px; height: 48px; left: 177px; top: 205px; position: absolute; background: #09D614; border-radius: 50%; color: white; font-size: 28px; text-align: center; line-height: 48px;">✓</div>
  
  <div style="left: 115px; top: 275px; position: absolute; color: #111; font-size: 20px; font-weight: 600;">You're on the list</div>
  <div style="width: 245px; left: 78px; top: 312px; position: absolute; color: #555; font-size: 10px;">Your place at TechNova '27 is reserved. Keep an eye on your inbox for the event schedule and check-in details.</div>

  <div style="left: 78px; top: 365px; position: absolute; color: #666; font-size: 8px;">EVENT DATE</div>
  <div style="left: 78px; top: 378px; position: absolute; color: #111; font-size: 11px; font-weight: 700;">20 March 2027</div>

  <div style="left: 225px; top: 365px; position: absolute; color: #666; font-size: 8px;">LOCATION</div>
  <div style="left: 225px; top: 378px; position: absolute; color: #111; font-size: 11px; font-weight: 700;">Saveetha campus</div>

  <div style="width: 254px; height: 1px; left: 74px; top: 410px; position: absolute; background: #BDBDBD;"></div>
  <div style="width: 240px; left: 78px; top: 422px; position: absolute; color: #444; font-size: 10px;">Bring your student ID and this confirmation on event day.</div>

  <div style="width: 140px; height: 30px; left: 131px; top: 515px; position: absolute; background: #162A8A; border-radius: 6px;"></div>
  <div style="left: 155px; top: 524px; position: absolute; color: white; font-size: 10px; font-weight: 700;">BACK TO EVENT</div>
</div>

// Frame: iPhone 17 - 3
width: 402px;
height: 874px;
position: relative;
background: #2B0000;
font-family: Inter, sans-serif;

// Banner Image
width: 402px;
height: 75px;
left: 0px;
top: 0px;
position: absolute;

// Status Card Container
width: 310px;
height: 540px;
left: 46px;
top: 140px;
position: absolute;
background: #E5E5E5;
border-radius: 24px;

// REGISTRATION COMPLETE Header
left: 98px;
top: 172px;
position: absolute;
color: #09C912;
font-size: 15px;
font-weight: 700;

// Checkmark Circle Badge
width: 48px;
height: 48px;
left: 177px;
top: 205px;
position: absolute;
background: #09D614;
border-radius: 50%;
color: #FFFFFF;
font-size: 28px;
text-align: center;
line-height: 48px;

// You're on the list
left: 115px;
top: 275px;
position: absolute;
color: #111111;
font-size: 20px;
font-weight: 600;

// Confirmation Subtext
width: 245px;
left: 78px;
top: 312px;
position: absolute;
color: #555555;
font-size: 10px;
line-height: 14px;

// EVENT DATE & LOCATION
left: 78px;
top: 378px;
position: absolute;
color: #111111;
font-size: 11px;
font-weight: 700;

left: 225px;
top: 378px;
position: absolute;
color: #111111;
font-size: 11px;
font-weight: 700;

// Divider & Student ID Note
width: 254px;
height: 1px;
left: 74px;
top: 410px;
position: absolute;
background: #BDBDBD;

width: 240px;
left: 78px;
top: 422px;
position: absolute;
color: #444444;
font-size: 10px;
line-height: 14px;

// BACK TO EVENT Button & Text
width: 140px;
height: 30px;
left: 131px;
top: 515px;
position: absolute;
background: #162A8A;
border-radius: 6px;

left: 155px;
top: 524px;
position: absolute;
color: #FFFFFF;
font-size: 10px;
font-weight: 700;
```

## OUTPUT:
![alt text](<Screenshot (207).png>)

## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
