# Changelog

## 1.0.0-beta.1 (first beta)

The first public beta of DOWEE, the virtual Arduino robot lab for classrooms.

**New**
- **Windows desktop app.** Install DOWEE and start a class from the Start menu:
  - the teacher dashboard opens in its own window, and students join from any browser on the same Wi-Fi;
  - closing the window asks before stopping the class;
  - class data is kept in `%APPDATA%\DOWEE`.
- **Line follower course.** Nine steps in which every student builds one program, from an empty sketch to a PID racer:
  - motors, sensors, a first follower, calibration, the line position, P, D, the lost-line search, then tuning and racing;
  - each step continues the student's own code, in Code or in Blocks;
  - **Catch up** loads a working version of the step before, and the teacher can turn it off.
- **Line follower seminar plan.** One click loads a half-day plan with a discussion question for each activity ("Talk about it"). Plus **Big arena** for the projector (View menu or F).
- **Feedback without an account:** teachers and solo users send feedback with a short form. GitHub stays available for people with an account.
- **Feedback button** (💬):
  - students send feedback to their teacher;
  - teachers see it in the new **Feedback** tab and can pass it on to GitHub with one click.
- **Security hardening** of the classroom server:
  - only DOWEE's own pages can send commands (Host, Origin and JSON checks);
  - PIN guessing limits, connection limits and timeouts;
  - protective headers, and save errors shown on the dashboard.
  
  See SECURITY.md.

**Also in this beta**
- Six playgrounds: Line following, RC race, Robot soccer, Sumo, Obstacle room and Test lab. Plus Blocks mode with a block for every Arduino function, PRIMM lessons, missions, fix-the-bug challenges and Advanced PID.
- Classroom mode: join by link or QR code, lesson plans, live roster, raised hands, handouts, lock, results with CSV export, battles, several classes and PINs.

**Coming soon** (the playgrounds work, but their lessons are being written):
- Sumo, Obstacle room, RC race and Robot soccer show as **Coming soon** to students.
  - The teacher can open them, and can let a class preview them in Settings.
  - Solo users can choose **Try the preview**.
- Each will get a step-by-step course like the line follower's. See the [roadmap](https://github.com/crepe34/DOWEE-ROBO-LAB/issues?q=is%3Aissue+label%3Aroadmap).

**Known limits**
- Windows only for the desktop app. On macOS and Linux, run the classroom with Node.js: unzip `DOWEE-server-v1.0.0-beta.1.zip` and type `npm start` (see the README).
- The installer is not code-signed: Windows SmartScreen asks you to confirm the first time.
