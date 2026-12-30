# Dinoroar
<img width="1545" height="1999" alt="Dinoroar (1)" src="https://github.com/user-attachments/assets/4eea541a-4964-423a-b888-b6d76cd0c683" />

# What is Dinoroar? 
My project is named Dinoroar. Dinoroar is a keychain that plays the dino game (the one that you get when you loose internet). It features Orph as the dino jumping over rocks and ducking under little boxes. I get bored really easially and at places I cant pull my phone out (school) im practially falling asleep. So I made this, it doesnt do anything world changing but it just brings a little joy into my life. 

# How to assemble? 
1) Solder pin Headers to the XIAO Rp2040
2) Solder Cherry Mx 1U key switches to the PCB 
3) Solder the 4 pin socket onto the PCB 
4) Hold the boot button and plug in the RP2040 then drag the compiled binary file onto the board 
      https://www.youtube.com/shorts/bDwgBBL8KW0?is=CQgSNBlLHPtqDU_G - toutorial
5) Unplug From Power 
6) Plug in the 1.3 IN OLED screen to the 4 pin header 
7) Plug into power and start playing
   
Optional) Print the back plate and attach with superglue/hot glue so the little solder nubs don't snag anything 

Optional) Put a keyring on the 4MM hole in the top left 

Photo for refrence:
<img width="1150" height="759" alt="forge hackclub com_projects_3299 - Google Chrome 12_28_2026 11_15_14 PM" src="https://github.com/user-attachments/assets/88271782-01bd-4430-88e9-6519461ec13c" />

Schematic:
<img width="1920" height="1064" alt="_Keys guide — Schematic Editor 12_28_2026 1_00_30 PM" src="https://github.com/user-attachments/assets/b945c97b-21f2-44b1-8169-abf0e9b2cbea" />

PCB:
<img width="1920" height="1064" alt="_Keys guide — PCB Editor 12_28_2026 6_01_24 PM" src="https://github.com/user-attachments/assets/643238b2-af1b-490d-b4bc-dc4bdff13874" />

# Known issues 
Occasionally the code will start to tweak and make you reset. After reseating the connections its fine but I'm hoping with the PCB being all reliably connected it fixes the issue but if it does not work then I can review the code and figure out how to fix it. Its a really non issue but would be a pain if the PCB doesnt fix it. Anyways it should be an easy fix so im happy with it. 

# Woah is that the stuff I used to make this no way thats crazy 

GrabCad Projects used:
1) https://grabcad.com/library/seeed-studio-xiao-rp2040-1 (XIAO RP2040)
2) https://grabcad.com/library/1-3-oled-display-128x64-1 (1.3 OLED screen)
3) https://grabcad.com/library/redragon-zt02-keyboard-switch-1 (Keyswitch)

Footprints that arent in KiCad 10 that I downloaded:

   1)https://www.snapeda.com/parts/102010428/Seeed%20Studio/view-part/ (XIAO RP2040)

# BOM (Table format)
| Name | Price (USD) | Link (Mainly Amazon) |
| --- | --- | --- |
| XIAO Rp2040 | ~$10 | https://www.amazon.com/gp/product/B09NNVNW7M/ref=ox_sc_act_title_2?smid=A1YP59NGBNBZUR&th=1 |
| Keyswitches | ~$8 (could only find a 50 pack) | https://www.amazon.com/gp/product/B0H3NZGMFG/ref=ox_sc_act_image_1?smid=AUW9GMH4BHU3H&psc=1 |
| Pin Headers & Sockets | ~$9 | https://www.amazon.com/gp/product/B0B9MYBH6C/ref=ox_sc_act_title_3?smid=A2RVY1EQYPYVQD&th=1 |
| Screen | ~$7 | https://www.amazon.com/gp/product/B0HFSCMGWD/ref=ox_sc_act_title_4?smid=A2Z10KY0342329&psc=1 |
| PCB | ~$6 | https://cart.jlcpcb.com/quote?stencilLayer=2&stencilWidth=100&stencilLength=100&stencilCounts=5&plateType=1&spm=Jlcpcb.Homepage.1010 |
| Keycaps | ~$9 | https://www.amazon.com/Mechkeeb-Profile-Switches-Keyboard-Replacement/dp/B0BWDTBF1L?th=1 |
| Keyrings | ~$7 | https://www.amazon.com/Chain-Split-Keychain-Making-Jewelry/dp/B08SJP1H8L |
| Total | ~57 | :/ |

Made with <3 by Cha Cha Cha Charles! Funded by Forge.hackclub.com 
