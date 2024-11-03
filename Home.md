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

### Attiny85-AM
- https://github.com/solomonbstoner/Ridiculously-simple-Attiny85-AM-radio-transmitter
  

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

Here's a pseudocode outline for implementing **PSK31 (Phase-Shift Keying at 31.25 baud)** using the **phase control** feature of the AD9850. PSK31 is a digital modulation mode used in amateur radio that uses phase shifts to encode binary data. The AD9850 DDS chip can output signals with precise phase control, which is useful for generating phase-shifted signals for PSK31.

In PSK31, the binary "0" and "1" data are represented by **180-degree phase shifts**. With the AD9850, you can leverage its phase registers to switch the phase of the output signal accordingly.

### Pseudocode Outline

#### Setup
1. **Initialize AD9850**: Set up the AD9850 by defining the pins and resetting the device.
2. **Set Reference Frequency**: Calculate the frequency tuning word for the carrier frequency (e.g., 1 kHz or 1.5 kHz, common PSK31 frequencies).
3. **Define Phase Values**:
   - Phase 0 (for binary "1").
   - Phase 180 degrees (for binary "0").

#### Main Transmission Loop
1. **Convert Message to Binary Stream**:
   - Convert the text message into a binary data stream according to PSK31 encoding.
   - Optionally, use a Varicode table to map each character to its unique binary sequence for PSK31.

2. **Send Each Bit**:
   - For each bit in the binary data stream:
     - **Set Phase**:
       - If the bit is "1", set phase to 0 degrees.
       - If the bit is "0", set phase to 180 degrees.
     - **Update Phase Register on AD9850**:
       - Send the phase word to the AD9850 to adjust the phase.
     - **Delay for Baud Rate**:
       - Delay for the bit period (31.25 ms for PSK31, which is approximately 32 ms).
       - This gives the correct baud rate of 31.25 baud.

#### Example Pseudocode

```plaintext
Initialize AD9850 on pins W_CLK, FQ_UD, DATA, RESET

# Set the carrier frequency (e.g., 1 kHz for PSK31)
frequency = 1000  # Frequency in Hz
tuning_word = calculate_tuning_word(frequency, reference_clock=125000000)

# Define phase values
PHASE_0 = 0           # 0 degrees
PHASE_180 = 0x2000    # 180 degrees in AD9850 (this value depends on the phase resolution of AD9850)

# Load initial frequency
send_frequency_to_ad9850(tuning_word)
update_frequency()  # Pulse FQ_UD to apply frequency

# Encode the message in Varicode
binary_data_stream = encode_message_to_varicode("Hello World")

# Transmit each bit in the binary data stream
for bit in binary_data_stream:
    if bit == "1":
        set_phase(PHASE_0)       # Set phase to 0 degrees for binary "1"
    else:
        set_phase(PHASE_180)     # Set phase to 180 degrees for binary "0"
    
    update_phase()  # Pulse FQ_UD to apply the new phase
    
    delay(32 ms)  # Delay for one bit duration (31.25 baud)

# Helper Functions

function calculate_tuning_word(frequency, reference_clock):
    tuning_word = (frequency * 2^32) / reference_clock
    return tuning_word

function send_frequency_to_ad9850(tuning_word):
    # Break tuning word into 4 bytes and send via serial/parallel
    for each byte in tuning_word:
        send_byte_to_AD9850(byte)

function set_phase(phase_value):
    # Send phase value (in 14-bit phase register format) to AD9850
    send_byte_to_AD9850(phase_value)

function update_frequency():
    # Pulse FQ_UD pin to latch the frequency or phase update
    pulse_pin(FQ_UD)

function update_phase():
    # Similar to update_frequency, pulse FQ_UD to update only phase
    pulse_pin(FQ_UD)
    
function delay(ms):
    # Delay function to wait for specified milliseconds
    wait(ms)
```

### Explanation

- **Initialization**: Initializes the AD9850 and sets the desired carrier frequency.
- **Phase Setting**: Defines two phase values, **0 degrees** and **180 degrees**, to represent binary "1" and "0".
- **Binary Stream Transmission**: Encodes the message using PSK31’s Varicode, then loops through each bit, setting the phase according to the bit value.
- **Phase Update**: After each phase change, pulses `FQ_UD` to apply the change.
- **Bit Delay**: Waits for the duration of one bit (about 32 ms) to match PSK31’s 31.25 baud rate.

### Important Notes

- **Phase Resolution**: The AD9850 provides phase control in 14-bit resolution, which allows fine-tuning of phase shifts (e.g., 180 degrees corresponds to around half the maximum phase value).
- **Varicode Encoding**: PSK31 uses Varicode, where each character is represented by a unique binary sequence, helping with error resilience. Make sure to encode text messages accordingly before transmission.
- **Timing**: Accurate timing (31.25 ms per bit) is crucial to maintain the 31.25 baud rate for PSK31. Ensure that `delay(32 ms)` matches this as closely as possible.

This pseudocode provides a basic structure to use the AD9850’s phase control for PSK31. Implementing it on a microcontroller would involve adapting the `send_byte_to_AD9850()` function to communicate with the AD9850 over its control pins and fine-tuning the timing for accurate baud rate control.

Here's how you could implement **PSK31 on the TEC-1 Z80 SBC** using the **AD9850 DDS module** for phase-shift keying. This example will demonstrate how to control the AD9850 in **serial mode** using the TEC-1 to produce the necessary phase shifts for PSK31 encoding. 

To simplify, I’ll assume you have some way of controlling the AD9850 using available output pins on the TEC-1, as depicted in the schematic. This could involve using a PNP transistor for bit-banging, as shown in the USB serial interface part of the schematic.

### Detailed Approach for Implementation

Since PSK31 uses a **31.25 baud rate** (32 ms per bit) and **180-degree phase shifts** to represent binary 0 and 1, we’ll need to:

1. **Set a Base Frequency**: Use the AD9850 to generate a carrier frequency (e.g., 1 kHz).
2. **Control Phase Shifts**: Toggle between 0° and 180° phases by updating the phase register on the AD9850.
3. **Timing**: Maintain 32 ms intervals for each bit.

### Step-by-Step Pseudocode

#### 1. Setup
1. **Initialize the TEC-1 and AD9850**.
   - Define output ports and control pins for the AD9850.
   - Calculate the frequency tuning word based on the desired frequency.

#### 2. Load Frequency and Phase Data
1. **Set the Frequency Tuning Word**:
   - Send the tuning word for the base frequency to the AD9850.

2. **Set the Initial Phase**:
   - Set the phase to 0° as the initial phase.

#### 3. Transmit Data
1. **Convert the Message to Binary (PSK31 Encoding)**:
   - Convert each character to binary using PSK31’s Varicode.
   
2. **Send Each Bit**:
   - For each bit:
     - Set the phase to 0° for binary "1" and 180° for binary "0".
     - Update the phase on the AD9850.
     - Wait for 32 ms to maintain the 31.25 baud rate.

### Example Assembly Code Outline for the Z80

Here's an example outline for Z80 assembly to implement this on the TEC-1. I'll assume you have assigned specific pins for `W_CLK`, `FQ_UD`, `DATA`, and `RESET`.

```assembly
; Constants
FREQ_TUNING_WORD  EQU 0x12345678    ; Tuning word for desired frequency (calculated)
PHASE_0           EQU 0x0000        ; Phase register value for 0 degrees
PHASE_180         EQU 0x2000        ; Phase register value for 180 degrees
BIT_DELAY         EQU 32            ; Delay for 31.25 baud rate

; Setup: Initialize AD9850
START:
    CALL RESET_AD9850        ; Reset the AD9850
    CALL SET_FREQUENCY       ; Load the frequency tuning word

; Main transmission loop
TRANSMIT_MESSAGE:
    LD HL, MESSAGE           ; Load address of the message
    CALL CONVERT_TO_VARICODE ; Convert message to PSK31 Varicode
SEND_BITS:
    LD A, (HL)               ; Get next byte of Varicode data
    OR A                     ; Check if end of message
    JP Z, END_TRANSMIT
    CALL SEND_BIT            ; Send each bit of the Varicode data
    INC HL                   ; Move to next byte
    JP SEND_BITS

END_TRANSMIT:
    JP START                 ; Loop or halt

; Subroutine to reset the AD9850
RESET_AD9850:
    ; Pulse the RESET pin
    OUT (RESET_PIN), A
    NOP
    ; Set it low
    XOR A
    OUT (RESET_PIN), A
    RET

; Subroutine to load the frequency tuning word into AD9850
SET_FREQUENCY:
    LD BC, FREQ_TUNING_WORD
    CALL SEND_BYTE           ; Send byte 1
    CALL SEND_BYTE           ; Send byte 2
    CALL SEND_BYTE           ; Send byte 3
    CALL SEND_BYTE           ; Send byte 4
    XOR A                    ; Send control byte 0x00
    CALL SEND_BYTE
    CALL LATCH_UPDATE        ; Pulse FQ_UD to latch
    RET

; Subroutine to send a bit of data
SEND_BIT:
    BIT 7, A                 ; Check if bit is 1 or 0
    JP Z, SET_PHASE_180      ; If bit is 0, set to 180 degrees
    CALL SET_PHASE_0         ; Otherwise, set to 0 degrees
    CALL LATCH_UPDATE
    CALL DELAY_32_MS         ; Wait 32 ms for baud rate
    RET

SET_PHASE_0:
    ; Load phase word for 0 degrees
    LD BC, PHASE_0
    CALL SEND_BYTE
    CALL SEND_BYTE
    RET

SET_PHASE_180:
    ; Load phase word for 180 degrees
    LD BC, PHASE_180
    CALL SEND_BYTE
    CALL SEND_BYTE
    RET

; Subroutine to pulse FQ_UD for frequency/phase update
LATCH_UPDATE:
    OUT (FQ_UD_PIN), A       ; Pulse FQ_UD high
    NOP
    XOR A
    OUT (FQ_UD_PIN), A       ; Pulse FQ_UD low
    RET

; Subroutine to send a byte over the DATA line to the AD9850
SEND_BYTE:
    LD E, 8                  ; Loop 8 bits
SEND_BIT_LOOP:
    RLC B                    ; Rotate the next bit into carry
    JP NC, SEND_ZERO         ; If 0, send a low on DATA
    LD A, 1
    OUT (DATA_PIN), A        ; Send 1
    JP CLK_BIT
SEND_ZERO:
    XOR A
    OUT (DATA_PIN), A        ; Send 0
CLK_BIT:
    OUT (W_CLK_PIN), A       ; Pulse W_CLK high
    NOP
    XOR A
    OUT (W_CLK_PIN), A       ; Pulse W_CLK low
    DEC E
    JP NZ, SEND_BIT_LOOP
    RET

; Delay routine for 32 ms
DELAY_32_MS:
    ; Implement a delay loop or call a delay subroutine
    RET

; Data section
MESSAGE: DB "HELLO WORLD", 0
```

### Explanation of Code

1. **Setup**:
   - `RESET_AD9850`: Pulses the reset line to clear the AD9850.
   - `SET_FREQUENCY`: Loads the calculated tuning word for the base frequency, followed by the control byte and a pulse on `FQ_UD` to latch the frequency.

2. **Message Transmission**:
   - `TRANSMIT_MESSAGE` and `SEND_BITS`: These routines go through the binary stream of the Varicode-encoded message and send each bit.
   - `SEND_BIT`: Determines the phase (0° or 180°) based on the bit value and then updates the AD9850 phase.

3. **Phase Control**:
   - `SET_PHASE_0` and `SET_PHASE_180`: Load the phase register for 0° or 180° and pulse `FQ_UD` to update the phase.

4. **Bit Delay**:
   - `DELAY_32_MS`: Creates a 32 ms delay between each bit transmission for the 31.25 baud rate.

5. **Data and Control Lines**:
   - `SEND_BYTE`: Serially sends each byte by bit-banging the `DATA` and `W_CLK` lines.

This outline provides a Z80 assembly approach to implement PSK31 with phase-shift keying on the TEC-1, leveraging the AD9850’s phase control for each bit of data. Fine-tuning of delays and bit timing may be required for precise baud rate control.

 

