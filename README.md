# Ex09 Event Registration Web Application

# Date:02 DECEMBER 2026

# AIM:
To design, develop and deploy a web application for event registration.

##PROCEDURE:

Step 1: Open Figma and create a new design file.

Step 2: Design the home page for the Event Registration Website.

Step 3: Create an event listing page to display upcoming events.

Step 4: Design an event details page with event information.

Step 5: Create a registration form with name, email, and other details.

Step 6: Add buttons, colors, images, and interactive navigation.

Step 7: Create a prototype to connect all the pages.

Step 8: Test the design and share the Figma prototype link.


# DESIGN TOOL:
Figma

# CODE:

<!DOCTYPE html>
<html>
<head>
    <title>Event Registration</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="container">
        <h1>Event Registration</h1>
        <p>Register for your favourite event!</p>

        <form id="eventForm">
            <input type="text" id="name" placeholder="Enter Your Name" required>

            <input type="email" id="email" placeholder="Enter Your Email" required>

            <input type="tel" id="phone" placeholder="Enter Phone Number" required>

            <select id="event" required>
                <option value="">Select an Event</option>
                <option>Web Development Workshop</option>
                <option>Python Programming</option>
                <option>Technical Seminar</option>
                <option>AI Workshop</option>
            </select>

            <button type="submit">Register Now</button>
        </form>

        <h3 id="message"></h3>
    </div>

    <script src="script.js"></script>
</body>
</html>

# OUTPUT:
<img width="800" height="450" alt="image" src="https://github.com/user-attachments/assets/bac8de29-684f-4ca3-b72c-cd2b84e6b51c" />

# RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
