BOM found in .csv file

# What is this project?

  This is a project that aims to provide a method to display simple images on a small screen. Using a CH32v003 8-pin variant, this is meant to be a relatively compact and simple project. Images should be specified in program memory as it is the most abundant. To make the most out of the program memory, it is recommended to use delta compression or similar to store the least amount of data possible. It runs on a 1s LiPo battery that would power this for an estimated 1 day, yes, OLEDs consume lots of power. Right, the images will be displayed on the OLED as a slideshow or an animation. Both sides of the board will have ground planes as I heard that they are nice for preventing the board from becoming an inefficient antenna. Pretty proud of this for my first project.

# Specs 

  42.5*29.5mm small-ish design

  Uses a CH32v003m6 microcontroller

  SSD1306 OLED display

  Whopping 16 KB of Flash memory and 2 KB of SRAM

  Secure (I hope) JST connection to LiPo battery

  On-board USB charging to LiPo battery

  Ground plane on both top and bottom

Uhhhh, I think that's it

 # Images
 
KiCAD PCB design
<img width="1229" height="852" alt="image" src="https://github.com/user-attachments/assets/9b915b14-8a04-4d80-8c3f-4b20b62124be" />

OSH Park PCB render
<img width="1229" height="856" alt="image" src="https://github.com/user-attachments/assets/fca38c16-3c0f-4a36-9253-91bd8e320480" />


<img width="1229" height="856" alt="image" src="https://github.com/user-attachments/assets/638be9e9-9232-434c-ab7e-8aee39781e08" />

KiCAD 3D viewer model
<img width="1229" height="803" alt="image" src="https://github.com/user-attachments/assets/6b592d22-7f0c-4d02-86ed-c64cca3e5a39" />

Schematic
<img width="1250" height="885" alt="image" src="https://github.com/user-attachments/assets/3016898c-a2a4-4f77-bda3-d697cc51ee0a" />
