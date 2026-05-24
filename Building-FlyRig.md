# Building FlyRig

## Introduction

The Optogenetics FlyRig is a system to do optogenetic behavioral experiments with fruit flies. The system was designed by Eric Hoopfer and Aaron Heidgerken-Greene at Carleton College. The goal of this system is to provide a simple and flexible system that can be implemented with minimal cost and technical expertise.

Current versions of parts files, software code, and instruction manuals are located at [https://github.com/hoopfere/FlyRig/wiki](https://github.com/hoopfere/FlyRig/wiki).

## The system
The FlyRig system has three main components: the photostimulation rig, circuit board, and FlyRig software. The software runs most stably in a Windows environment, although it can be run on Macs.

![FlyRig System](https://github.com/hoopfere/FlyRig/blob/main/manuals/manual_media/build_flyRig/build_image1.png)
![FlyRig Circuit Board](https://github.com/hoopfere/FlyRig/blob/main/manuals/manual_media/build_flyRig/build_image2.png)
![FlyRig Software](https://github.com/hoopfere/FlyRig/blob/main/manuals/manual_media/build_flyRig/build_image3.png)



## Assembling the Photostimulation Rig

### Laser cut parts

The following parts should be cut on a laser cutter.

| Part | Quantity | Material |
|---|---|---|
| frontPanel1 | 1 | 3/16” nominal plywood |
| backPanel | 1 | 3/16” nominal plywood |
| sidePanels | 2 | 3/16” nominal plywood |
| topBottom | 2 | 3/16” nominal plywood |
| lockPin | 3-6 | 3/16” nominal plywood |
| ledInsert2 | 1 | 1/8” acrylic |
| arenaInsert | 1 | 1/8” white Delrin |
| cameraInsert | 1 | 1/8” acrylic or delrin |

**Note 1:** Wood parts can be cut from acrylic or Delrin to aid in cleaning. If so, the material should be 0.2” thick to fit in the slots.

![FlyRig Lasercut Parts](https://github.com/hoopfere/FlyRig/blob/main/manuals/manual_media/build_flyRig/build_image4.png)

### Assemble the structure

1. Assemble the top and bottom panels into the side panels.

2. Assemble the front and back panels.

3. The panels can be joined at T-slots using ½” 4-40 screws and square nuts or glued together.

4. Screw camera into cameraInsert plate.

5. Cut a piece of IR filter to match the size of the camera lens and affix it to the lens with glue.

6. The rig is designed to allow flexibility in the distance between the LED, chamber, and cameral plates. Insert the plates in the shelves and use the lock pin to keep the plates in place.

### Assemble LED plate

#### Attach LEDs to the plate

1. The LED plate is etched with three lines to guide the placement of the IR LED strips and squares where high-powered LEDs can be placed.

2. Cut three 20cm IR LED strips and affix them along the lines on the plate. Only cut the LED strips in the middle of the solder pads.

3. Affix the thermal stickers for the 10mm LEDs on the four squares in the center of the plate. Optionally, you can drive up to 8 LEDs with one circuit board. Circuit boards are available that allow independent control of 4 sets of LEDs, allowing for light control in different areas or multiple wavelengths of LEDs to be used.

4. Affix the LEDs to the thermal stickers using constant pressure on the base of the LED for about 30 sec.

**Attention!** The high-powered LEDs will be connected in series. Place them so that the positive pad of one faces the negative pad of the next one, as shown below.

#### Wire the LEDs

1. Connect the IR LED strips in parallel.

2. Connect positive to positive and negative to negative as shown below.

3. Cut 2’ lengths of wire (red and black) to run from IR strips to the circuit board and solder to pads on the IR1 strip. Solder the red wire to the positive pad and the black wire to the negative pad.

4. Connect the high-powered LEDs in series.

5. Beginning with LED1, connect its positive pad to the negative pad of LED2 with a piece of wire. Repeat with LED2 to LED3 and LED3 to LED4.

6. Cut 2’ lengths of wire to run from LED strips to the circuit board. Solder the black wire to the negative pad on LED1 and the red wire to the positive pad on LED4.

7. Attach female connectors to wires.

- Solder each wire onto the wire crimps.

- The high-powered LED wires should be connected to the 2-pin connector and the IR LED wires should be connected to the 3-pin connector.

- Insert the wires into the connectors as shown below.

8. Solder wires to the indicator LED (an infrared LED) and solder onto wires crimps for a 2-pin connector (same as high-powered LED wires).

### **Assemble the circuit board**

#### 1. Solder pins into Adafruit Quad DAC board (MCP4728)

- Cut down the pin strip to 6 pins (as shown).

- Insert the short end into the bottom of the board.

- Flip the board over so it faces up and solder the pins to the top of the board.

- Solder pins into the Adafruit Metro mini board

- Cut down the pins strip to 14 pins.

- Repeat the same procedure that you used for the DAC board.

- Solder the header connectors to the circuit board

- **Note:** It is easiest to first connect the header connectors to the two Adafruit boards and then insert the pins of the connectors into the board. This ensures that header pins are correctly aligned and makes soldering easier.

- Insert two rows of header connectors into the corresponding board slots on the Metro Mini and DAC board spaces on the circuit board.

- Lightly tape down the components to the top of the board to hold them in place.

- Flip the board over and solder the pins to the bottom of the board.

- Trim the excess pins with the wire cutters.

- Solder the remaining components into the board as shown below except for the LED driver

**Note:** The long wire of the indicator LED is the positive terminal. This should go into the upper slot on the board.

- Lastly, solder the LED driver to the board.

# **Download and Install FlyRig Software**

## **Option 1: Windows (executable)**

1. Download the latest executable version of FlyRig ([here](https://github.com/hoopfere/FlyRig/releases/tag/v1.7.0)).

## **Option 2: Windows (source code)**

1. Install LTS version of nodejs ([https://nodejs.org/en/](https://nodejs.org/en/)).

- When prompted, click on the box that says “Automatically install…”

- After installing, another window will appear asking whether to install additional tools. Press any key to continue (you’ll have to do that twice).

- It should then open a Windows PowerShell window and start installing Visual Studio (this can take a bit).

- Download git for Windows (64 bit setup) [https://git-scm.com/download/win](https://git-scm.com/download/win)

- Select default on all install steps. It will ask you to install additional packages -- do so

- Launch nodejs “command prompt” not “nodejs”. The the following commands at the prompt and hit Return after each.

- cd Documents

- mkdir FlyRig

- cd FlyRig

- git clone https://github.com/CC-IS/CCIS-2020-011-FlyRig.git

- cd CCIS-2020-011-FlyRig

- npm install 

## **Option 3: Mac (source code)**

1. Download node (nodejs.org/en/download)

2. Open the Terminal and type the following commands and hit Return after each.

- cd Documents

- mkdir FlyRig

- cd FlyRig

- git clone [https://github.com/CC-IS/CCIS-2020-011-FlyRig.git](https://github.com/CC-IS/CCIS-2020-011-FlyRig.git)

- Make sure you are in the /Documents/FlyRig/CCIS-2020-011-FlyRig folder before typing: npm install


## **Install Silicon Lab driver (for Arduino Board)**

1. Download and install [Silicone Labs COM port driver](https://www.silabs.com/documents/public/software/CP210x_Universal_Windows_Driver.zip).

2. Open the Device Manager, click “Update driver” on the Silicone Labs device, and browse to the unpacked zip folder that was downloaded.

3. Restart your computer

## **Load Arduino code onto the circuit board**

1. Download [Arduino](https://www.arduino.cc/en/software) software.

2. Download the following Arduino files [here](https://github.com/CC-IS/CCIS-2020-011-FlyRig/tree/25ce5046805b52be34f6a6d21ddb878376a71f90/arduino%20program/lightController) and extract them. You should have 3 files:

- lightController.ino

- serialParse.h

- timeOut.h

- Connect the Arduino Metro Mini board to the computer with the Micro USB cable.

- Select the correct port for the board: Tools>Port.

- Launch the Arduino program and open the lightController.ino file.

- Verify the code by clicking on the “check” button in the upper left corner.

- You may need to install the following Arduino libraries:

- When you see “Done” at the end, you can proceed to upload the code to the board.

- Upload the code by clicking on the “→” button in the upper left corner.

- Your board is now ready to use!

- **Note:** The most common error you will encounter is if the wrong port was selected for the board. Select a different port and try uploading again.

## **Assemble the system**

1. Connect the camera to the computer.

2. Connect the Adafruit Metro Mini to the computer (if not already connected).

3. Plug the LED, IR, and indicator LEDs into the board.

4. Connect the power supply.

5. Launch the FlyRig software.

**Note:** If the power supply is connected but the Metro Mini board is not, the LEDs will remain on at full intensity.

## **Start FlyRig**

### **Windows executable version**

- Double-click on FlyRig.exe icon

### **Window (source code)**

- Launch nodejs “command prompt” and type:

- cd FlyRig/CCIS-2020-011-FlyRig

- npm start

### **Mac (source code)**

- To run FlyRig, open a terminal window and type:

- cd Documents/FlyRig/CCIS-2020-011-FlyRig

- npm start