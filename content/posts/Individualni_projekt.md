+++
date = '2025-09-22T20:24:11+02:00'
draft = false
title = 'Self-Tuning Electric Ukulele'
linkTitle = 'Self-Tuning Ukulele'
kicker = 'Project 06 · Mechatronics · Individual project'
lead = 'ELEUKO: an electric ukulele that plucks its own strings, measures their frequency and tunes itself with stepper motors.'
menu = "main"
weight = 25
tags = [
    "Ukulele",
    "Mechatronics",
]
+++

<script type="module" src="https://cdn.jsdelivr.net/npm/@google/model-viewer/dist/model-viewer.min.js"></script>

## 1 Concept

The goal of the project is to build a prototype of a self-tuning electric ukulele. As the sketch below shows, the plan is to move the entire tuning mechanism into the body of the instrument and thereby hide the whole self-tuning system, which will be covered by panels cut on a plotter. I also want to place the mechanism that automates the tuning inside the body.

It will consist of a pick driven by a stepper motor, whose motion is transmitted through a gear to a rack. The pick passes over a string and plucks it. A piezo sensor placed in the bridge records the resulting frequency; the signal passes through a buffer into the Arduino, which evaluates it and sends a command to the corresponding stepper motor. The motor then turns the tuning mechanism and tensions the particular string so that it is correctly tuned. The project will also include an output from the Arduino to a jack connector.

<figure class="narrow">
  <img src="/267993_ZPC_25/images/Ukulele_nacrt.png" alt="Prototype sketch">
  <figcaption><b>Fig. 1</b> — Prototype sketch</figcaption>
</figure>

## 2 Development

<blockquote>
  <p>“A journey of a thousand miles begins with a single step.”</p>
  <cite>Chinese proverb</cite>
</blockquote>

### 2.1 Electronics and first challenges

After the initial design and description of the self-tuning ukulele principle, I started researching and ordering the electronic components. The primary goal of prototype zero was to wire up all electronic components and get them communicating with the Arduino. I wanted to solve this part of the project as early as possible, since I had never worked with Arduino or electronics before, so it was my biggest challenge.

Right at the start, I ran into the problem that the Arduino did not have enough digital pins to control four stepper motors. I solved this by using two PCF expansion modules, which are controlled via two analog pins and provide a total of 16 digital outputs, exactly what I needed. I assembled the circuit and used only test code to read the frequency from a store-bought ukulele. With this code, I tested how the servo and the stepper motors responded when moving from string to string.

<figure class="video-narrow">
  <video controls muted playsinline preload="metadata">
    <source src="/267993_ZPC_25/videos/ELETEST.mp4" type="video/mp4">
    Your browser does not support video playback.
  </video>
  <figcaption><b>Video 1</b> — The first electronics prototype in operation</figcaption>
</figure>

### 2.2 Frequency measurement and sensor selection

The next problem was measuring the frequency of the string. I considered two options: reading the frequency from a piezo sensor or using a microphone. The first option was technically more demanding and more accurate, but also considerably more expensive, as it would require a higher-quality sensor. I therefore chose a microphone-based solution and kept the output for connecting to an amplifier completely independent of the Arduino circuit. This also made the user independent of an amplifier, so the ukulele could also be used as a purely acoustic instrument. I then bought a lower-cost piezo sensor to extend the product's functions without increasing production costs.

<figure class="narrow">
  <img src="/267993_ZPC_25/images/ELEZAPOJENI.jpg" alt="Piezo sensor wiring">
  <figcaption><b>Fig. 2</b> — Piezo sensor wiring</figcaption>
</figure>

### 2.3 Wireless control and electronics design

To keep the instrument as clean as possible, without unnecessary controls, I decided to extend the project with a Wi-Fi module as an optional add-on. This makes it possible to control the tuning wirelessly, for example through a web interface or a mobile app, which avoided the need for physical buttons and displays that would spoil the look of the instrument. I also decided to connect only the communication from the Wi-Fi module to the Arduino, since I did not need any feedback from the instrument.

Below is a schematic of the whole project, designed in KiCad. The heart of the system is a combination of the Arduino UNO and Wemos D1 mini microcontrollers, which combines conventional control with Wi-Fi connectivity. To use the pins efficiently, two PCF8574AP I/O expanders on the I2C bus control four stepper motors and one servo motor through four ULN2003 driver units. The schematic also includes a MAX4466 microphone and integrated power management with an LM2596 regulator, which provides a stable 5 V from the 12 V input supply.

<figure class="on-white">
  <img src="/267993_ZPC_25/images/SCHEME.svg" alt="Circuit schematic">
  <figcaption><b>Fig. 3</b> — Circuit schematic</figcaption>
</figure>

### 2.4 Mechanical design and the first prototype

The next step was designing the mechanical part of the ukulele. In 3D CAD, I modelled the first prototype of the body and neck to test clearances and the seating of the motors, gears and sensors. I 3D-printed the model and test-assembled all the parts. The test confirmed that most dimensions and part fits were correct, which allowed me to move on to the first complete prototype.

However, a problem arose with the neck, which was not horizontal. I therefore moved on to a second iteration, in which I remodelled the entire body. I changed the angle of the neck joint by 15° relative to the top surface of the body, which eliminated the problem. Another change was replacing the piezo sensors glued under the top of the body with a piezo sensor placed directly under the bridge, which saved a significant amount of space.

<figure>
  <model-viewer src="/267993_ZPC_25/images/Ukulele.glb" alt="3D model of the assembly" auto-rotate camera-controls ar></model-viewer>
  <figcaption>Interactive 3D model of the assembly — drag to rotate</figcaption>
</figure>

<figure>
  <img src="/267993_ZPC_25/images/Ukulelecele.png" alt="ELEUKO model in Inventor">
  <figcaption><b>Fig. 4</b> — ELEUKO model in Inventor</figcaption>
</figure>

<figure>
  <img src="/267993_ZPC_25/images/Ukulelemech.png" alt="Section through the plucking mechanism">
  <figcaption><b>Fig. 5</b> — Section through the plucking mechanism</figcaption>
</figure>

<figure>
  <img src="/267993_ZPC_25/images/Ukuleleout.png" alt="Section through the ELEUKO body">
  <figcaption><b>Fig. 6</b> — Section through the ELEUKO body</figcaption>
</figure>

### 2.5 Design iterations and playing tests

I reached a prototype that worked in terms of playing after two further iterations, and the third version already allowed testing of both playing and the tuning mechanisms. I installed tuning pegs in the body and locked them with screws. These served both to fix the gears onto the tuning pegs and to create friction through preload, so that the strings would not loosen on their own.

I tuned the ukulele by hand and tested its basic function. As you can see and hear in the video below, the instrument plays quite cleanly, and to my surprise it was very pleasant to play. It is clear, however, that the ukulele is rather quiet, which I had expected, and that is why I added a piezo sensor under the bridge.

<figure>
  <video controls muted playsinline preload="metadata">
    <source src="/267993_ZPC_25/videos/HRANI.mp4" type="video/mp4">
    Your browser does not support video playback.
  </video>
  <figcaption><b>Video 2</b> — First acoustic playing test</figcaption>
</figure>

### 2.6 String tensioning and the tuning mechanism

Further testing focused on tensioning the strings. It turned out that reaching the correct frequency requires quite a high tightening torque. Originally, I used 5 V BYJ-48 motors with an additional 2:1 gear reduction. However, this configuration was not sufficient even to tension the A string, let alone the E string, which is the most demanding in terms of the required torque.

I therefore gradually iterated the gear ratio and bought stronger 12 V BYJ-48 motors. After five more iterations, I achieved sufficient torque even for the E string. The final configuration was a 12 V BYJ-48 motor with a 6:1 gear ratio.

<figure>
  <img src="/267993_ZPC_25/images/KOLECKA.jpg" alt="Original gear iterations">
  <figcaption><b>Fig. 7</b> — Original gear iterations</figcaption>
</figure>

### 2.7 Plucking mechanism

Testing the plucking mechanism brought further challenges. I originally planned to use a standard servo with a 180° range, but this range was not sufficient. Because of the pinion-to-rack transmission, I needed a linear travel of about 60 mm, which would have required too large a pinion. I therefore chose a continuous-rotation servo, which had to be controlled differently.

The plucking mechanism itself required four more iterations, during which I tuned the parameters of the pick to achieve a sufficiently loud sound. Another problem was that the height of the strings above the body changed as they were tensioned. I solved this by adjusting the neck with a screw before tuning and by adding a calibration function.

<figure>
  <video controls muted playsinline preload="metadata">
    <source src="/267993_ZPC_25/videos/BRNKANI.mp4" type="video/mp4">
    Your browser does not support video playback.
  </video>
  <figcaption><b>Video 3</b> — Plucking and string-tightening test</figcaption>
</figure>

### 2.8 Software and the tuning algorithm

After successfully testing the mechanics, the next step was connecting the hardware with the software. The biggest challenge was reliably detecting the frequency of the string. Because of the Arduino's limited dynamic memory, it was difficult to obtain correct results. I used a MAX4466 microphone placed near the plucking mechanism. The signal was processed using the fast Fourier transform (FFT), from which the frequency was determined.

Once I started getting reasonable results, I moved on to data processing. The microphone was programmed to measure only for a limited time. This measurement window produced hundreds of results, from which I filtered out values above 700 Hz and below 150 Hz, as these were noise from the servo or the surroundings.

From this dataset, I then selected values that were close to each other both in time and in value, specifically within a tolerance of ±1 Hz. For a measurement to be considered valid, at least five such values had to occur. I then averaged these valid values, so the Arduino produced one resulting frequency for each measurement window. This was compared with the target value, and their difference was converted into an absolute value that was used to calculate how long to tighten the string. All other cases were evaluated as zero.

<figure>
  <video controls muted playsinline preload="metadata">
    <source src="/267993_ZPC_25/videos/MIKROFON.mp4" type="video/mp4">
    Your browser does not support video playback.
  </video>
  <figcaption><b>Video 4</b> — Plucking and frequency-reading test</figcaption>
</figure>

### 2.9 Automated tuning and final tests

Next, I adapted the logic for automated tuning. Since I used a continuous-rotation servo without an encoder for plucking, the algorithm had to account for this. From its Home position, the servo stepped to the right. One step consisted of rotating the servo for 300 ms, while the frequency measurement window started after 50 ms and lasted 2 s from the start of the servo's rotation. This time offset helped to suppress the noise the servo made while moving.

If no non-zero frequency was recorded during the measurement window, the servo continued with another step in the same direction. Otherwise, the stepper motor of the corresponding string, determined by a string counter, was turned. This partially tuned the string, but it was not known to what extent, so the stepping had to continue to fine-tune the same string. The step following a stepper-motor movement was always made in the opposite direction. The algorithm repeated until a frequency within ±0.5 Hz of the target value was measured.

Once the correct frequency was measured, the system moved on to the next string. Two situations could occur here. If the last step had been made to the right, stepping continued in the same direction until the next string sounded. If the last step had been made to the left, the stepping direction changed and one non-zero measurement window was ignored.

When the counter reached the A string, the servo swept three times from one end position to the other. This sounded all the strings and told the user that the tuning sequence had finished. The algorithm then stopped, and the plucking mechanism remained in the Home position, to the left of the G string.

Thanks to these adjustments, I carried out the first successful test, in which the whole algorithm ran without errors and tuned all the strings. The entire process, from a detuned ukulele to complete tuning, took about two minutes. There were, however, occasional errors that caused a frequency not to be measured. Although these errors were relatively rare, when they occurred they disrupted the whole algorithm and it had to be restarted. Even so, this was a very important test that confirmed the concept worked and allowed it to be developed further.

<figure>
  <video controls muted playsinline preload="metadata">
    <source src="/267993_ZPC_25/videos/1_FUNKCNI.mp4" type="video/mp4">
    Your browser does not support video playback.
  </video>
  <figcaption><b>Video 5</b> — First successful automated tuning test</figcaption>
</figure>

### 2.10 Body and Wi-Fi module

To enclose the body, I decided to model a typical ukulele shape, sized so that both the electronics and the load-bearing part would fit inside. For the top plate, I chose acrylic glass, into which I engraved technical symbols and markings that serve as design elements. To make them stand out, I filled the engraved grooves with tempera paint.

<figure>
  <div class="pair">
    <img src="/267993_ZPC_25/images/DESKA0.jpg" alt="Top plate before finishing">
    <span>→</span>
    <img src="/267993_ZPC_25/images/DESKA1.jpg" alt="Top plate after finishing">
  </div>
  <figcaption><b>Fig. 8</b> — Finishing the top plate of the body</figcaption>
</figure>

I designed the user interface to be as simple and intuitive as possible. I added three buttons to control automated tuning. The calibration button simply moves the plucking mechanism from one end position to the other to make sure the strings are tight enough for automatic tuning. The second button starts the tuning algorithm after a one-second delay, and the third one stops it.

I also added functions for manually tightening and loosening the stepper motors. Connecting to the module only requires entering a password in the phone's Wi-Fi settings and then typing the module's IP address into a web browser. This procedure therefore works on any device that can connect to a network.

<figure class="small">
  <img src="/267993_ZPC_25/images/APP.png" alt="ELEUKO control app interface">
  <figcaption><b>Fig. 9</b> — User interface of the ELEUKO control app</figcaption>
</figure>

After building the functional part into the body enclosure, all functions had to be tested one final time and the parameters fine-tuned to account for the changed resonant frequencies caused by modifying the whole structure. The code was adjusted for the poorer detection of the G string, which was measured incorrectly in roughly one in ten cases, a fairly satisfactory result for the tuning algorithm.

<figure>
  <video controls muted playsinline preload="metadata">
    <source src="/267993_ZPC_25/videos/CELEK.mp4" type="video/mp4">
    Your browser does not support video playback.
  </video>
  <figcaption><b>Video 6</b> — Demonstration of the individual functions</figcaption>
</figure>

<figure class="crop">
  <video controls muted playsinline preload="metadata">
    <source src="/267993_ZPC_25/videos/ELEHRANI.mp4" type="video/mp4">
    Your browser does not support video playback.
  </video>
  <figcaption><b>Video 7</b> — Playing the finished ELEUKO</figcaption>
</figure>

## 3 Possible improvements

After finishing the project, I reflected on it. Its biggest shortcomings were the limited space and the computing limits of the solution used. For more stable operation and better results, I would use an ESP32 module in a second version of the prototype, as it offers more computing power and saves space, being smaller and removing the need for a separate Wi-Fi module. It would also be worth reinforcing the connection between the inner body and the neck, improving the acoustic properties and adjusting the ergonomics so that the neck is more comfortable to hold.

Another possible direction for the project is commercialisation. Before starting, it would be necessary to set out an investment plan and join one of the online investment platforms for start-ups to raise initial capital. The design would also need to be adapted for injection moulding, and a custom programmable board would have to be developed. The start-up's brand should focus on premium self-tuning instruments, made with an emphasis on design and on ergonomics tailored to each user.

## 4 Appendices

### Arduino code

{{< codewindow file="assets/code/ARDUINO.ino" >}}

### Wi-Fi module code

{{< codewindow file="assets/code/WIFI.ino" >}}
