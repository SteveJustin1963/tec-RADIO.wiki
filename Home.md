### QRP in the context of amateur radio (Ham Radio):

**QRP in Amateur Radio:**

- is low-power radio transmissions. power levels of 5 watts or less. 
- make it more difficult to establish long-distance communications, 
- rely on efficient antennas, good propagation conditions, and skillful operating techniques 
- QRP is portable in the field 
- amateur radio contests 
- DIY , build ur own transmitters, receivers, and antennas, modify "homebrew" 
- QRPp less than 1 watt. 
- morsecode
- digital modes such as FT8, PSK31, and JT65, which can make weak-signal communication possible even with very low power.
- clubs


## simple data modes

- PSK31 is popular , uses phase-shift keying to transmit text messages at a relatively low data rate. works under weak signal conditions.
- FT8 and FT4 part of the WSJT-X software suite for weak-signal highly structured protocol effective for bad propagation conditions 
- RTTY variations in the frequency of the carrier signal. 
- Slow-Scan Television (SSTV) 
- Packet Radio similar data over internet
- FSK441 for meteor scatter communication 

need the appropriate hardware sound card interface or a digital mode-specific transceiver like WSJT-X or FLdigi

## on a Z80 Single Board Computer (SBC) 
use PSK31 
- easy option
- low data rate 31.25 baud. 
- simple modulation phase-shift keying two phases (0 and 180 degrees). narrow bandwidth, efficiency in weak signal 
- need to code PSK31 modem software to input/output audio tones. PSK31 modulation and demodulation algorithms, phase-shift keying and input and display text messages. Account for any timing and synchronization requirements, as PSK31 relies on precise timing for symbol synchronization.


### Ref
- https://github.com/solomonbstoner/Ridiculously-simple-Attiny85-AM-radio-transmitter
- 
