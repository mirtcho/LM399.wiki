# LM399/ ADR1399 project

## 1. Project goals
 - create model of particular Voltage reference sample - parameters like temperature coefficient, long term drift, temperature hysteresis, power up-down hysteresis are calculated based of long term data processing.
  - detect pop-corn and 1/f noise in multichannel configuration
  - achieve much better performance compared to the classical analog approach.

## 2. Hardware top view
![HW1](https://github.com/mirtcho/LM399/blob/main/doc/wiki_img/HW_TOP1.png)

## 3. Software data flow - top view

![](https://github.com/mirtcho/LM399/blob/main/doc/wiki_img/SW1.png)
 
 – The signals are sampled differential. 
 - The assumption is that samples are statistical independent the noise power at a specific frequency is simply the addition of the noise power of the signal pair.
 - The number of differential channels N is calculated
    N = n*(n-1)/2
 -  The block diagram below uses only 3 input signals for simplicity.
   N = 3*2/2 = 3
	A = X1-X2
	B = X1-X3
	C = X2-X3
 - for 4 input signals  = N=4*3/2=6 ; X1-X2, X1-X3, X1-X4, X2-X3, X2-X4, X3-X4
 - The fist input signal noise is calculated with the following equation.
  X1=(1/3)*(((X1+X2)+(X1+X3)+(X1+X4))-(1/2)*((X2+X3)+(X2+X4)+(X3+X4)))
 - The general rule for noise calculation is:
  Xi=1/(n-1)*(SumWith(Xi)-1/(n-2)*SumWithout(Xi))
 - The first stage LPF filters the broadband noise. Cutoff frequency of 50Hz is chosen.  LPF filters has reset input to flush/ or refill the history pipeline.
## 4. Software features
 - pop corn noise detector – not only detect by calculate the amplitude of each Vref channel
 - TC estimation
 - Long term polynomic calculation
 - Add humidity Vref model
 - power cycle behavior
## 5. Pictures
this chapter shows development steps of LM399/ADR1399 hardware

- six channel LM399/ADR1399 measurement board. Zener output is filtered with 5,6Ohm+220nF/cerco X7R. All components are pre-baked at T=128C for 8 hours.

![BreadBoard-not ready yet.](https://github.com/mirtcho/LM399/blob/main/doc/wiki_img/BreadBoard1.jpg)









