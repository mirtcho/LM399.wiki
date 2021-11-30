# LM399/ ADR1399 project

## 1. Project goals
 - create model of particular Voltage reference sample - parameters like temperature coefficient, long term drift, temperature hysteresis, power up-down hysteresis are calculated based of long term data processing.
  - detect pop-corn and 1/f noise in multichannel configuration
  - achieve much better performance compared to the classical analog approach.

## 2. Motivation and How do I Came to This Idea.
 I've started with development of DC voltage reference used for calibration. At first tiome it seems to be easy. There are two solutions. LTZ1000/ADR100 and LM399/ ADR1399. Circuits are well known, there are plenty of reference designs with those components. Depending of what are the priority you choose certain design. e.g. low drift, low noise, high long term stability. The problem with all precision analog designs is that they are not production ready. You cannot simply follow certain reference design procedures and expect the same performance across all boards. At the end you have to measure 

## 3. Hardware top view
![HW1](https://github.com/mirtcho/LM399/blob/main/doc/wiki_img/HW_TOP1.png)

## 4. Software data flow - top view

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
## 5. Software features
 - pop corn noise detector – not only detect by calculate the amplitude of each Vref channel
 - TC estimation
 - Long term polynomic calculation
 - Add humidity Vref model
 - power cycle behavior

## 6. Timeline
[Time Line Hardware](https://github.com/mirtcho/LM399/wiki/TimeLine)







