# Introduction
* NGC requires a self-service kiosk allowing attendees to check in for convention talks 
they have previously booked. The system will run in full screen on a Raspberry Pi 
connected to a monitor and keyboard.

# Objectives
* Reduce registration queues when users are booking and signing in to events
* provide accurate attendance records to use for analysis later
* deliver a simple, easy to use self-service experience

# Intended Solution
* My initial intended solution for being able to complete this project was through the use of sqlite. I have since changed my solution to using mySql as it allows you to access an external database meaning you don't need a sqlite database file. 
* I intend to allow the user to be able to check in for their booking by logging in using the booking reference they would be given upon booking for events. This prevents other users logging in as anyone else as well as a way to manage who has and hasn't checked in for their bookings and which ones specifically.
* I can then prevent duplicate check-ins by using a table in the database and updating it when a user enters that they want to check in meaning this value will be checked when a user enters their booking reference



