# Project progress and Pictures 

## 1. Timeline
this chapter shows development steps of LM399/ADR1399 hardware - breadboard to final PCB. From simple mechanical case to complex temperature comapensated environment with independent voltage supply.
### 18.11.2021
- six channel LM399/ADR1399 measurement board. Zener output is filtered with 5,6Ohm+220nF/cerco X7R. All components are pre-baked at T=128C for 8 hours.

![BreadBoard-not ready yet.](https://github.com/mirtcho/LM399/blob/main/doc/wiki_img/BreadBoard1.jpg)

### 30.11..2021
Breadboard electrical part is ready. Initial tests are promising
All six LM399 are close to each other. Max diference is under 22mV. ADS1256 is entering area where hi is designed for - measuring small differential signals.
![6xLM399 + ADS1256+stm32H753](https://github.com/mirtcho/LM399/blob/main/doc/wiki_img/IMG_20211129_164947.jpg)
![IR board](https://github.com/mirtcho/LM399/blob/main/doc/wiki_img/IR_2311.jpg)
 - ToDo list short term
1. Finish mechanical part using the breadboard
2. Update Altium schematics
3. Make and order PCB
4. Mechanical tasks - a lot
5. Start finally with firmware /software.
I'm still far away from the main goal of this project and area where I'm confident - signal processing, control theory and software.

