# keeb-K1
This is my keyboard design for the KEEB program from Hack Club.

[![View PCB on KiCanvas](https://hack.club/pcb-badge)](https://kicanvas.org/?repo=https://github.com/SSRWuhan/keeb-K1/tree/main/PCB)

<img width="1128" height="577" alt="keyboard" src="https://github.com/user-attachments/assets/9512c976-f118-4e0b-b51c-ddb026b79cab" />

This is my very first keyboard! I have designed it so that you can have 6 configurable keys for macros or any other thing, along with joystick for scrolling or for using it as a mouse.

This was my first time making a PCB and writting firmware. Even though I already have experience with CAD, I did learn a few new things while making this.

There were a few issues that I realized while physically building the keyboard. First of all, I noticed that I had accidentally flipped the pin positions for the joystick and as such, was unable to connect the joystick module in there. I later fixed it in the PCB file, along with positioning it correctly. Afterwards, I found out that in order to insert keycaps on the MX switches, I need to push them below what I had initially expected. As such, they wouldn't go on the switches if I use the top cover plate. So I had to also remove that from my physical Build. I later fixed the top cover in Onshape, and now it should hopefully work if used. I also then realized that my firmware actually didn't support the joystick module on the Raspberry Pi Pico, and I needed to manually add support to it. But I didn't do that since I couldn't get the joystick connected in the first place.

This project is still in active development. I have made it in real life. But, my designed case had some flaws, so the joystick won't fit in it. Also, The firmware is complete, but joystick support wasn't implemented since it didn't fit into the case.

![Keyboard](photos/photo%2012.png)


PCB:
<img width="1628" height="872" alt="image" src="https://github.com/user-attachments/assets/b766f12a-5322-4ae8-9c56-eed8a544a815" />

Schematic:
<img width="1207" height="654" alt="image" src="https://github.com/user-attachments/assets/96691f26-994d-4c88-953a-9ec4da5d77c3" />

Please check the attached BOM.csv file in the repo.

Additionally, the Onshape case files can be found here: [https://cad.onshape.com/documents/2183f5a9dc3f528ae43e5df6/w/0ccfa23a812405eb4031eeb2/e/91c99f1be3f6a34f9f2042e3](https://cad.onshape.com/documents/2183f5a9dc3f528ae43e5df6/w/0ccfa23a812405eb4031eeb2/e/91c99f1be3f6a34f9f2042e3)
