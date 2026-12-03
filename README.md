# DOWEE ROBO LAB

**DOWEE: your virtual Arduino robot.** A robotics lab for the classroom. Students program **Dowee**, a real Arduino robot, with drag-and-drop **blocks** or real **Arduino code**, and watch it drive on screen: following a line, racing, or pushing an opponent out of a sumo ring. The same code runs on the real robot.

![DOWEE: a virtual Arduino robot lab for your class. Students code a line-following robot with blocks or Arduino C.](https://raw.githubusercontent.com/crepe34/DOWEE-ROBO-LAB/main/docs/images/banner.png)

- **For ages 9 to 20.** Younger students start with blocks; older ones write code.
- **No robots needed.** Every student gets their own robot on screen, so the whole class can practise at once.
- **No internet or accounts.** Your laptop hosts the class over the school Wi-Fi. Students only need a browser.

> **This is a beta (1.0.0-beta.1).** Some parts are still being built (see [Coming soon](#coming-soon)). Please tell us what you think with the 💬 button in DOWEE.

## Get started (Windows)

1. **Download** `DOWEE-Setup-1.0.0-beta.1.exe` from the [Releases page](https://github.com/crepe34/DOWEE-ROBO-LAB/releases).
2. **Install it.** Windows may say "Windows protected your PC", because the beta isn't signed yet: press **More info → Run anyway**.
3. **Start DOWEE** from the Start menu. Your teacher dashboard opens.
4. When Windows asks whether DOWEE may use the network, tick **Private networks** and press **Allow**. Without this, students can't join.
5. Press **Show join screen**. Students scan the QR code, or type the link, on a laptop, tablet or phone on the same Wi-Fi, type their name, and they're in.

That's it. Your classes are saved on your laptop and come back next time. To stop the class, close the window (DOWEE asks first).

### Using a Mac or Linux?

The desktop app is coming. Until then, you can run the classroom with [Node.js](https://nodejs.org) (version 18 or newer):

1. Download `DOWEE-server-v1.0.0-beta.1.zip` from the [Releases page](https://github.com/crepe34/DOWEE-ROBO-LAB/releases) and unzip it.
2. Open a terminal in the `DOWEE` folder and type `npm start`.
3. The teacher dashboard opens in your browser at `http://localhost:8080/teacher`. Leave the terminal open while you teach.

## What students do

![A student's PID line follower driving the Snake track, with its Arduino code beside it](https://raw.githubusercontent.com/crepe34/DOWEE-ROBO-LAB/main/docs/images/line-follower.jpg)

- **Meet Dowee:** a picture of the robot and its parts (motors, line sensors, ultrasonic "eyes", Bluetooth).
- **Lessons:** each one goes *Predict → Run → Investigate → Modify → Make*. Students guess what will happen before they run anything.
- **The line follower course:** nine steps in which every student builds their own line-following robot program, from making the wheels turn to a fast, smooth racer that uses PID control.
  - Each step adds one new idea to the student's own program.
  - **Catch up** helps anyone who falls behind.
- **Missions and stars, hints when stuck, and fix-the-bug challenges.**

![Blocks mode: a course step with its lesson, the blocks, and the real Arduino code they make](https://raw.githubusercontent.com/crepe34/DOWEE-ROBO-LAB/main/docs/images/blocks.jpg)

*In Blocks mode, the real Arduino code is shown under the blocks.*

- **Real-robot behaviour:** motors need a push to start, batteries run down, and sensors aren't perfect. A "Competition day" world makes every robot a little different, just like real ones.

## What you can do as the teacher

![The teacher dashboard: a live class with each student's step, status and progress, and a raised hand](https://raw.githubusercontent.com/crepe34/DOWEE-ROBO-LAB/main/docs/images/teacher-dashboard.jpg)

- **See everyone live:** who's online, what they're working on, raised hands, and whose program crashed.
- **Plan the lesson:** pick lessons, or load the ready-made **line follower seminar** (a half-day plan with discussion questions). Lock the whole class to one activity when you're presenting.
- **Show it on the projector:** a big arena view, and students' programs racing or battling each other.
- **Results:** progress for every student, stars, and predictions they got right, with a download for your gradebook.
- **Settings:** which playgrounds the class can open, blocks for beginners or the full set, hints on or off, Catch up on or off, and a class PIN.
- **Feedback:** messages your students send with the 💬 button land in your **Feedback** tab.

## The robot

Dowee is a standard, low-cost Arduino robot you can build for real:

| Part | What it does |
|---|---|
| Arduino Uno | The brain that runs the students' code |
| L298N motor driver + 2 TT gear motors | The wheels |
| 5-channel IR line sensor (pins A0–A4) | Sees the black line |
| HC-SR04 ultrasonic sensor (pins 11 and 12) | Measures the distance to walls and robots |
| HC-05 Bluetooth module (pins 0 and 1) | Remote control from a phone |

## Coming soon

In this beta, **Line following** and the **Test lab** are finished. These playgrounds already work, but their step-by-step lessons are still being written, so students see them as **Coming soon**:

| Playground | What's coming |
|---|---|
| Sumo | Stay in the ring, find the opponent, aim the charge, and beat the toughest robot |
| Obstacle room | Stop before walls, turn away, follow a wall, and find the goal without bumping |
| RC race | Drive with a remote control: every key, speed levels, smooth driving, racing the computer |
| Robot soccer | Aim, pass, and a robot striker that finds the ball by itself |
| Mac and Linux app | A desktop app like the Windows one |

You can always open these playgrounds yourself. To let a class try them early, turn on **Settings → Students can preview the unfinished playgrounds**. Progress is tracked on the [roadmap](https://github.com/crepe34/DOWEE-ROBO-LAB/issues?q=is%3Aissue+label%3Aroadmap).

## Feedback and help

- **In DOWEE:** press 💬 at the top.
  - **Students** send their message to their teacher, not to the internet.
  - **Teachers** send theirs, or pass on a student's, with the **feedback form**. No account is needed.
- **On GitHub:** if you have a GitHub account, you can also [send feedback, report a problem, or suggest an idea](https://github.com/crepe34/DOWEE-ROBO-LAB/issues/new/choose) here.
- **Privacy:** DOWEE doesn't collect anything and doesn't send data anywhere. Student names and work stay on the teacher's laptop.

## Safety

DOWEE is made for a school network. Only DOWEE's own pages can control a class, students can't reach the teacher's controls, and the desktop app only shows your own class. [SECURITY.md](SECURITY.md) explains this in detail, and how to report a security problem privately.

---

Changes are listed in [CHANGELOG.md](CHANGELOG.md). DOWEE uses [Blockly](https://github.com/google/blockly) and [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator): see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
