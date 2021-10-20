# LM399/ ADR1399 project

## 1. Project goals
 - create model of particular Voltage reference sample - parameters like temperature coefficient, long term drift, temperature hysteresis, power up-down hysteresis are calculated based of long term data processing.
  - detect pop-corn and 1/f noise in multichannel configuration
  - achieve much better performance compared to the classical analog approach.

## 2. Hardware top view
![HW1](https://github.com/mirtcho/LM399/blob/main/doc/wiki_img/HW_TOP1.png)

## 3. Software data flow - top view

![](https://github.com/mirtcho/LM399/blob/main/doc/wiki_img/SW1.png)

 – Signals are sampled differential. The number of differential channels N is calculated
    N = n*(n-1)/2
 -  The block diagram below uses only 3 input signals for simplicity.
   N = 3*2/2 = 3
	A = X1-X2
	B = X1-X3
	C = X2-X3
 - The first stage LPF filters the broadband noise. Cutoff frequency of 50Hz is chosen.  LPF filters has reset input to flush/ or refill the history pipeline.
## 4. Software features
 - pop corn noise detector – not only detect by calculate the amplitude of each Vref channel
 - TC estimation
 - Long term polynomic calculation
 - Add humidity Vref model
 - power cycle behavior
 






