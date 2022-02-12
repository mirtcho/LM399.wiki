### 1. Sensor technologies
### 2. Device parameters
### 3. PT100/PT1000
Leads:Pt base Ni-wire  
Proposed connection technologies:welding, crimping and Soldering  
lood lengtes (L):een/B/C: 10mm ± 1mm   2B: 5mm ± 0.5mm  
langdurige stabiliteit:Max. R0 drift 0.04% na 1000 h op 500°C  
trillingen weerstand:minstens 40g acceleratie bij 10 tot 2000Hz, afhankelijk installatie  
schokbestendigheid:minstens 100g acceleratie met 8 ms halve sinus, afhankelijk installatie  
omgevingsomstandigheden:Unhoused voor droge omgevingen alleen  
isolatie:& #65310; 100 MQ op 20 °; & #65310; 2 MQ op 500°C  
zelf verwarming:0.6 K/mW op 0 °C  
responstijd:Water huidige (v = 0.4 m/s): t0.5 = 0.04 s  
t0.9 = 0.12 s  
Air stream (v = 2 m/s): t0.5 = 2.2 s  
t0.9 = 7.0 s  
meten huidige:100Ω: 0.3 tot 1.0 mA  
1000Ω: 0.1 tot 0.3 mA (zelf verwarming heeft te worden beschouwd)  
  
Heraeus M222, Pt Temperature Sensor according to DIN EN 60751  

The measuring point for the nominal resistance is 8 mm from the end of the sensor body.
Temperature Range of Tolerance ClassTemperature Range of Tolerance Class
Tolerance Class F 0.1 (1/3 B) 0 °C to +150 °C
Tolerance Class F 0.15 (A) -50 °C to +300 °C
Tolerance Class F 0.3 (B) -70 °C to +500 °C
The specified tolerance classes refer to continuous operation.
Class F 0.3 also applies up to +550 °C for short periods.
Temperature CoefficientTemperature Coefficient
TCR = 3850 ppm/K
Response TimeResponse Time
Water (v = 0.4 m/s): t0.5 = 0.05 s
t0.9 = 0.15 s
Air (v = 2 m/s): t0.5 = 3 s
t0.9 = 10 s
Measuring CurrentMeasuring Current
Pt100 Ω: 0.3 to 1 mA
Pt500 Ω: 0.1 to 0.7 mA
Pt1000 Ω: 0.1 to 0.3 mA
(self-heating has to be considered)

Long-Term Stability
Typical drift of R(0 °C) is 0.04 % after 1000 hours at +500°C.
Self-HeatingSelf-Heating
0.4 K/mW at 0 °C
Connection TechnologyConnection Technology
Welding, Crimping, Brazing
Lead TypeLead Type
Pt clad Ni-wire
Tensile Strength of LeadsTensile Strength of Leads
≥ 9N
### ADS1220  
Idac=10,50,100,250,500,1000,1500uA  
Vref=2.048V internal  
Gain=1....128  
Sample rates=20,45,90,175 S/sec  

### 4. Multimeters resistance measurements  
Fluke 89 IV  
  - 100uA - PT100, PT 1000  
  - 10uA - NTC 7K  

Brymen 869  
  - 400uA PT100   
  - 70uA  PT1000  
  - 10uA NTC 7k  

### 6.Design decisions
* Sensor current  
PT100  I=250uA - 0.3 to 1 mA  (self-heating 0.4 K/mW =+2,5°mC)  Rref=10,7k Uref=2,675V  
PT1000 I=100uA - 0.1 to 0.3 mA  (dT=+4°mC)  Rref=10,7k Uref=1.07V  
NTC 5k - TBD  
NTC 10k - TBD  
