# Ex08 Event Registration Web Application
## Date:

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
index.html
<!DOCTYPE html>
  <html lang="en">
   <head>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta charset="utf-8">
      <title>Competitions</title>
      <link rel="stylesheet" href="globals.css">
      <link rel="stylesheet" href="style.css">
    </head>
  <body>
     <main class="items-page">
     <header>
    <img
        class="saveetha-logo"
        src="img/saveetha-logo-1.png"
        alt="Saveetha Engineering College Autonomous, affiliated to Anna University, TNEA code 1216"
      >
   </header>
  <form aria-labelledby="competitions-heading">
  <h1 class="text-wrapper" id="competitions-heading">Competitions:</h1>
  <fieldset aria-label="Available competitions">
   <input
          class="ellipse"
          id="VADA EATING"
          name="competition"
          type="radio"
          value="VADA EATING"
        >
<label class="div" for="VADA EATING">VADA EATING</label>
<input
          class="ellipse-3"
          id="WATER FILLING"
          name="competition"
          type="radio"
          value="WATER FILLING"
        >
<label class="text-wrapper-2" for="WATER FILLING">WATER FILLING</label>
<input
          class="ellipse-5"
          id="BALOON AIR FILLING"
          name="competition"
          type="radio"
          value="BALOON AIR FILLING"
        >
<label class="text-wrapper-3" for="BALOON AIR FILLING">BALOON AIR FILLING</label>
<input
          class="ellipse-4"
          id="BALOON AIR FILLING"
          name="competition"
          type="radio"
          value="BALOON AIR FILLING"
        >
<label class="text-wrapper-4" for="EATING LEMON">EATING LEMON</label>
<input
          class="ellipse-2"
          id="musical-chair"
          name="competition"
          type="radio"
          value="musical-chair"
        >
      <label class="text-wrapper-5" for="musical-chair">Musical chair</label>
    </fieldset>
   </form>
  </main>
 </body>
</html>

Stle.css

style.css
.login-page,
.register-page,
.items-page {
  width: 100%;
  min-width: 700px;
  max-width: 700px;
  min-height: 840px;
  position: relative;
  margin: 0 auto;
  display: none;
  font-family: Helvetica, Arial, sans-serif;
}

.login-page.active,
.register-page.active,
.items-page.active {
  display: block;
}

.saveetha-logo {
  position: absolute;
  top: 42px;
  left: 65px;
  width: 569px;
  height: 115px;
  aspect-ratio: 4.97;
  object-fit: contain;
  background-color: #ffffff;
}


.login-page {
  background-color: #26c2a3;
}

.login-page .label-username {
  position: absolute;
  top: 230px;
  left: 75px;
  color: #ffffff;
  font-size: 26px;
  font-weight: 400;
  text-shadow: 0px 1px 2px #00000040;
}

.login-page .input-username {
  position: absolute;
  top: 270px;
  left: 75px;
  width: 550px;
  height: 65px;
  background-color: #d9d9d9;
  border: none;
  font-size: 24px;
  padding: 0 15px;
  box-sizing: border-box;
}

.login-page .label-password {
  position: absolute;
  top: 380px;
  left: 75px;
  color: #ffffff;
  font-size: 26px;
  font-weight: 400;
  text-shadow: 0px 1px 2px #00000040;
}

.login-page .input-password {
  position: absolute;
  top: 420px;
  left: 75px;
  width: 550px;
  height: 65px;
  background-color: #d9d9d9;
  border: none;
  font-size: 24px;
  padding: 0 15px;
  box-sizing: border-box;
}

.login-page .login-btn {
  position: absolute;
  top: 540px;
  left: 310px;
  background: transparent;
  border: none;
  color: #ffffff;
  font-size: 28px;
  cursor: pointer;
  text-shadow: 0px 1px 2px #00000040;
}

.login-page .nav-link {
  position: absolute;
  top: 610px;
  left: 225px;
  color: #ffffff;
  font-size: 20px;
  text-decoration: underline;
  cursor: pointer;
}


.register-page {
  background-color: #16f0f0;
}

.register-page .label-name {
  position: absolute;
  top: 290px;
  left: 55px;
  color: #000000;
  font-size: 28px;
}

.register-page .input-name {
  position: absolute;
  top: 285px;
  left: 250px;
  width: 350px;
  height: 36px;
  background-color: #d9d9d9;
  border: none;
  font-size: 20px;
  padding: 0 10px;
}

.register-page .label-email {
  position: absolute;
  top: 375px;
  left: 55px;
  color: #000000;
  font-size: 28px;
}

.register-page .input-email {
  position: absolute;
  top: 370px;
  left: 250px;
  width: 350px;
  height: 36px;
  background-color: #d9d9d9;
  border: none;
  font-size: 20px;
  padding: 0 10px;
}

.register-page .label-password {
  position: absolute;
  top: 460px;
  left: 55px;
  color: #000000;
  font-size: 28px;
}

.register-page .input-password {
  position: absolute;
  top: 455px;
  left: 265px;
  width: 360px;
  height: 36px;
  background-color: #d9d9d9;
  border: none;
  font-size: 20px;
  padding: 0 10px;
}

.register-page .forgot-password {
  position: absolute;
  top: 545px;
  left: 55px;
  color: #000000;
  font-size: 28px;
  text-decoration: none;
}

.register-page .nav-link {
  position: absolute;
  top: 620px;
  left: 55px;
  color: #000000;
  font-size: 22px;
  text-decoration: underline;
  cursor: pointer;
}


.items-page {
  background-color: #20e898;
}

.items-page form,
.items-page fieldset {
  margin: 0;
  padding: 0;
  border: 0;
}

.items-page .text-wrapper {
  position: absolute;
  top: 215px;
  left: 45px;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
}

.items-page .div {
  position: absolute;
  top: 310px;
  left: 120px;
  color: #000000;
  font-size: 28px;
  white-space: nowrap;
  cursor: pointer;
}

.items-page .text-wrapper-2 {
  position: absolute;
  top: 348px;
  left: 120px;
  color: #000000;
  font-size: 28px;
  white-space: nowrap;
  cursor: pointer;
}

.items-page .text-wrapper-3 {
  position: absolute;
  top: 386px;
  left: 120px;
  color: #000000;
  font-size: 28px;
  white-space: nowrap;
  cursor: pointer;
}

.items-page .text-wrapper-4 {
  position: absolute;
  top: 424px;
  left: 120px;
  color: #000000;
  font-size: 28px;
  white-space: nowrap;
  cursor: pointer;
}

.items-page .text-wrapper-5 {
  position: absolute;
  top: 485px;
  left: 155px;
  color: #000000;
  font-size: 28px;
  white-space: nowrap;
  cursor: pointer;
}

.items-page .ellipse,
.items-page .ellipse-2,
.items-page .ellipse-3,
.items-page .ellipse-4,
.items-page .ellipse-5 {
  position: absolute;
  left: 95px;
  width: 10px;
  height: 10px;
  margin: 0;
  padding: 0;
  appearance: none;
  -webkit-appearance: none;
  background-color: #000000;
  border: 0;
  border-radius: 50%;
  cursor: pointer;
}

.items-page .ellipse { top: 320px; }
.items-page .ellipse-3 { top: 358px; }
.items-page .ellipse-5 { top: 396px; }
.items-page .ellipse-4 { top: 434px; }
.items-page .ellipse-2 { top: 495px; left: 130px; }

.items-page .ellipse:checked,
.items-page .ellipse-2:checked,
.items-page .ellipse-3:checked,
.items-page .ellipse-4:checked,
.items-page .ellipse-5:checked {
  background-color: #ffffff;
  outline: 3px solid #000000;
}

.items-page .logout-link {
  position: absolute;
  bottom: 40px;
  left: 45px;
  color: #000000;
  font-size: 22px;
  text-decoration: underline;
  cursor: pointer;
}
```

## OUTPUT:
![alt text](<Screenshot 2026-12-18 105900-1.png>)
![alt text](<Screenshot 2026-12-18 105847.png>)
![alt text](<Screenshot 2026-12-18 110233.png>)
## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
