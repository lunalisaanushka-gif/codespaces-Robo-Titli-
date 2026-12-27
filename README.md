# codespaces-Robo-Titli-# Line Follower Robot

A small Arduino robot that follows a black line on a light floor. I built it as a beginner project, so the code is short and easy to change. It uses two IR sensors and an L298N motor driver, and that's about it.

## What you need

- Arduino Uno (or a clone)
- L298N motor driver
- 2 DC gear motors with wheels, plus a caster wheel
- 2 IR line sensor modules (the common TCRT5000 type)
- Battery pack (6-9V works well)
- Jumper wires and a chassis
- Black electrical tape for the track, on a white or light surface

## Wiring

| Part | Arduino pin |
|------|-------------|
| Left IR sensor (OUT) | D2 |
| Right IR sensor (OUT) | D3 |
| L298N ENA | D5 |
| L298N IN1 | D7 |
| L298N IN2 | D8 |
| L298N ENB | D6 |
| L298N IN3 | D9 |
| L298N IN4 | D10 |

Power the sensors from the Arduino's 5V and GND. The battery goes to the L298N, and the Arduino, L298N and battery must all share a common ground. If the robot does nothing or acts strangely, a missing common ground is the first thing to check.

Mount the two sensors at the front, one on each side of where the line will pass, so the line runs between them when the robot is going straight. They should sit close to the floor, about 5-10 mm up.

## How it works

The logic is simple:

- Neither sensor sees the line: the line is in the middle, so drive straight.
- Left sensor sees the line: the robot has drifted off to the right, so steer left.
- Right sensor sees the line: steer right.
- Both sensors see the line: this is probably an intersection or a finish mark, so stop.

## Uploading the code

I wrote and edited the file in Visual Studio, but Visual Studio can't upload to an Arduino without an extension. So the easiest way is:

1. Open `line_follower.ino` in Visual Studio (or any text editor) and make your changes.
2. Open the same file in the Arduino IDE.
3. Pick **Tools > Board > Arduino Uno** and choose your port.
4. Click **Upload**.

After you power the robot on, it waits two seconds before moving, so you have time to put it on the track.

## Settings you can change

All of these are at the top of the sketch:

| Setting | What it does |
|---------|--------------|
| `LINE_IS_HIGH` | Set to `false` if your sensors output LOW when they're over the line |
| `FORWARD_SPEED` | Speed when going straight (0-255) |
| `TURN_FAST` / `TURN_SLOW` | Wheel speeds while turning. A negative number spins that wheel backwards |
| `START_DELAY` | How long to wait after power-on, in milliseconds |
| `DEBUG` | Prints sensor readings to the Serial Monitor at 9600 baud |

## Troubleshooting

**The robot turns away from the line.** Either flip `LINE_IS_HIGH`, or swap the left and right sensor wires.

**It never stops moving or never moves at all.** Open the Serial Monitor and watch the `L:` and `R:` values. Turn the little potentiometer on each sensor module until it reads 1 on the black line and 0 on the floor.

**It wobbles a lot or overshoots corners.** Lower `FORWARD_SPEED`. A slower robot follows a line much better than a fast one.

**One motor spins the wrong way.** Swap that motor's two wires on the L298N.

**It loses the line on sharp corners.** Two sensors can only do so much. A 3 or 5 sensor array with PID control would handle tight curves better, and that's what I'd like to try next.

## Possible improvements

- Add more sensors and use PID control for smoother driving
- Add a recovery routine for when the robot loses the line completely
- Add an ultrasonic sensor so it stops when something is in the way
