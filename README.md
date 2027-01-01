# keeb-K1
This is my keyboard design for the KEEB program from Hack Club.

[![View PCB on KiCanvas](https://hack.club/pcb-badge)](https://kicanvas.org/?repo=https://github.com/SSRWuhan/keeb-K1/tree/main/PCB)

<img width="1128" height="577" alt="My physically built keyboard" src="https://github.com/user-attachments/assets/9512c976-f118-4e0b-b51c-ddb026b79cab" />

This is my very first keyboard! It is made with the Raspberry Pi Pico. It has every single essential key a normal keyboard would have. I also have designed it so that you can have 6 configurable keys for macros or any other thing, along with joystick (that currently doesn't work) for scrolling or for using it as a mouse. All the keys in this keyboard are 1u except the spacebar. The keyboard also supports Vial, so it can be configured using Vial.

This was my first time making a PCB and writing firmware. Even though I already have experience with CAD, I did learn a few new things while making this.

There were a few issues that I realized while physically building the keyboard. First of all, I noticed that I had accidentally flipped the pin positions for the joystick and as such, was unable to connect the joystick module in there. I later fixed it in the PCB file, along with positioning it correctly, for this I just placed my module on the board and measured the error in positioning. Afterwards, I found out that in order to insert keycaps on the MX switches, I need to push them below what I had initially expected. As such, they wouldn't go on the switches if I use the top cover plate. So I had to also remove that from my physical Build. I later fixed the top cover in Onshape, and now it should hopefully work if used. I just removed the parts that covered the MX switches. I also then realized that my firmware actually didn't support the joystick module on the Raspberry Pi Pico, and I needed to manually add support to it. But I didn't do that since I couldn't get the joystick connected in the first place. I also don't have a stabilizer for the spacebar since that part is not avaliable in my local area. I wanted to get that from Daraz at first, but they ran out of that part.

As of now, most of my keyboard works. All the keys work, along with Vial support. The only things missing are the top part of the case, a stabilizer and the joystick.

This is my first case design
![Keyboard](photos/photo%2012.png)

This is my case design after fixing it
![Keyboard](photos/photo%2014.png)
(Honestly, I really like this new design 😃)


PCB:
<img width="1629" height="877" alt="PCB" src="https://github.com/user-attachments/assets/3d9e03f3-102b-4787-8c5b-4f14736db51f" />

Schematic:
<img width="1207" height="654" alt="Schematic" src="https://github.com/user-attachments/assets/96691f26-994d-4c88-953a-9ec4da5d77c3" />

Please check the attached BOM.csv file in the repo.

Additionally, the Onshape case files can be found here: [https://cad.onshape.com/documents/2183f5a9dc3f528ae43e5df6/w/0ccfa23a812405eb4031eeb2/e/91c99f1be3f6a34f9f2042e3](https://cad.onshape.com/documents/2183f5a9dc3f528ae43e5df6/w/0ccfa23a812405eb4031eeb2/e/91c99f1be3f6a34f9f2042e3)

Also, you can check this project on Reddit and YouTube,

[Reddit](https://www.reddit.com/r/RASPBERRY_PI_PROJECTS/comments/1yqsh3j/my_raspberry_pi_pico_keyboard_project/)

[YouTube](https://youtu.be/xlUWKkpOogQ)
