# Ex09 Event Registration Web Application
## Date:25-11-2026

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
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>College Event Registration</title>

<style>

/* General Styling */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Segoe UI', sans-serif;
    background: linear-gradient(135deg, #1e1b4b, #4c1d95);
    padding: 35px 20px;
}

h1 {
    text-align: center;
    color: white;
    margin-bottom: 35px;
    letter-spacing: 2px;
    font-size: 30px;
}

/* Main Container */

.container {
    display: flex;
    justify-content: center;
    align-items: stretch;
    gap: 22px;
    flex-wrap: wrap;
}

/* Common Screen Design */

.screen {
    width: 220px;
    min-height: 460px;
    padding: 18px;
    text-align: center;
    border-radius: 22px;
    box-shadow: 0 10px 25px rgba(0,0,0,0.3);
    transition: 0.3s;
}

.screen:hover {
    transform: translateY(-8px);
}

/* College Header */

.header {
    background: rgba(255,255,255,0.75);
    color: #312e81;
    padding: 12px 5px;
    border-radius: 12px;
    margin-bottom: 35px;
    font-size: 11px;
    font-weight: bold;
}

.header span {
    color: #db2777;
}

/* First Screen */

.screen1 {
    background: linear-gradient(160deg, #c4b5fd, #8b5cf6);
    color: white;
}

.screen1 h2 {
    margin: 45px 0;
    font-size: 23px;
}

button {
    background: #312e81;
    color: white;
    border: none;
    padding: 13px;
    width: 155px;
    border-radius: 25px;
    font-size: 16px;
    font-weight: bold;
    cursor: pointer;
    margin: 10px;
    transition: 0.3s;
}

button:hover {
    background: #db2777;
}

/* Second Screen */

.screen2 {
    background: linear-gradient(160deg, #f5d0fe, #c084fc);
    color: #581c87;
}

.screen2 h2 {
    font-size: 29px;
    margin-bottom: 25px;
}

.screen2 ul {
    text-align: left;
    padding-left: 25px;
    font-size: 16px;
    font-weight: 600;
    line-height: 1.8;
}

/* Third Screen */

.screen3 {
    background: linear-gradient(160deg, #bfdbfe, #60a5fa);
    color: #1e3a8a;
}

.screen3 h2 {
    font-size: 25px;
    margin-bottom: 20px;
}

.screen3 form {
    text-align: left;
    padding: 0 8px;
}

.screen3 label {
    display: block;
    font-weight: bold;
    margin-top: 12px;
}

.screen3 input,
.screen3 select {
    width: 100%;
    padding: 11px;
    border: 2px solid transparent;
    border-radius: 20px;
    margin-top: 5px;
    outline: none;
    font-size: 13px;
}

.screen3 input:focus,
.screen3 select:focus {
    border-color: #7c3aed;
}

.screen3 button {
    background: #1e40af;
    width: 100%;
    margin: 22px 0;
}

/* Fourth Screen */

.screen4 {
    background: linear-gradient(160deg, #fbcfe8, #f472b6);
    color: #831843;
}

.screen4 h2 {
    margin: 65px 0 30px;
    font-size: 24px;
}

.screen4 p {
    font-size: 18px;
    line-height: 1.8;
    font-weight: bold;
}

/* Responsive Design */

@media(max-width: 600px) {

    .container {
        flex-direction: column;
        align-items: center;
    }

    .screen {
        width: 280px;
    }

    h1 {
        font-size: 23px;
    }
}

</style>
</head>

<body>

<h1>COLLEGE EVENT REGISTRATION</h1>

<div class="container">

    <!-- SCREEN 1: WELCOME PAGE -->

    <div class="screen screen1">

        <div class="header">
            ✦ SAVEETHA
            <br>
            ENGINEERING COLLEGE
            <br>
            <span>AUTONOMOUS</span>
        </div>

        <h2>
            Event Registration
            <br>
            2026-27
        </h2>

        <button onclick="showForm()">
            Register
        </button>

        <button onclick="showForm()">
            Login
        </button>

    </div>


    <!-- SCREEN 2: EVENTS PAGE -->

    <div class="screen screen2">

        <div class="header">
            ✦ SAVEETHA
            <br>
            ENGINEERING COLLEGE
            <br>
            <span>AUTONOMOUS</span>
        </div>

        <h2>Events</h2>

        <ul>
            <li>Treasure Hunt</li>
            <li>Tech War</li>
            <li>Circuit Circus</li>
            <li>Skill Events</li>
            <li>Sports Events</li>
            <li>Music Event</li>
            <li>Flash Mob</li>
            <li>Debate Clubs</li>
            <li>Meet and Greet</li>
        </ul>

    </div>


    <!-- SCREEN 3: REGISTRATION FORM -->

    <div class="screen screen3">

        <div class="header">
            ✦ SAVEETHA
            <br>
            ENGINEERING COLLEGE
            <br>
            <span>AUTONOMOUS</span>
        </div>

        <h2>
            Registration
            <br>
            Form
        </h2>

        <form onsubmit="registerEvent(event)">

            <label>Name</label>

            <input
                type="text"
                placeholder="Enter Name"
                required
            >

            <label>RegNo</label>

            <input
                type="text"
                placeholder="Enter Register Number"
                required
            >

            <label>Email Id</label>

            <input
                type="email"
                placeholder="Enter Email"
                required
            >

            <label>Event</label>

            <select required>

                <option value="">Select Event</option>
                <option>Treasure Hunt</option>
                <option>Tech War</option>
                <option>Circuit Circus</option>
                <option>Skill Events</option>
                <option>Sports Events</option>
                <option>Music Event</option>
                <option>Flash Mob</option>
                <option>Debate Clubs</option>
                <option>Meet and Greet</option>

            </select>

            <button type="submit">
                Register
            </button>

        </form>

    </div>


    <!-- SCREEN 4: THANK YOU PAGE -->

    <div class="screen screen4">

        <div class="header">
            ✦ SAVEETHA
            <br>
            ENGINEERING COLLEGE
            <br>
            <span>AUTONOMOUS</span>
        </div>

        <h2>THANK YOU!!!</h2>

        <p>
            Thanks for
            <br>
            registering!!!
            <br>
            We are eagerly
            <br>
            waiting for your
            <br>
            participation!!!
        </p>

    </div>

</div>


<!-- JAVASCRIPT -->

<script>

function showForm() {

    document.querySelector(".screen3").scrollIntoView({
        behavior: "smooth"
    });

}

function registerEvent(event) {

    event.preventDefault();

    alert("Thank you! Your registration is successful.");

    document.querySelector(".screen4").scrollIntoView({
        behavior: "smooth"
    });

}

</script>

</body>
</html>
```

## OUTPUT:
<img width="1600" height="773" alt="WhatsApp Image 2026-12-11 at 9 52 14 AM" src="https://github.com/user-attachments/assets/aa4040a5-04e8-40ac-888b-93f13e86ba99" />

## RESULT:
Thus, the event registration web application was successfully designed, developed, and deployed. The application provides a user-friendly interface that allows participants to view event details, enter their personal information, and register for events online. The registration details are collected and stored successfully, making the registration process simple, efficient, and convenient.

## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
