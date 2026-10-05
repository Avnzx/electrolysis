## Terminology
- UL = Units of Lye; 1UL = 0.1mA * 1s = 0.1mC [milliCoulomb]
- "continuous dose"; Assumed to be multiple false triggers inside a single
  follicle, any activations within ≤ 500ms (end of prev. pulse to start of new
  pulse) should be considered as a single "continuous dose"
- "--" or "NOTE:" delimits a comment


## List of Requirements
- MUST have two operation MODES
    - "DOSE" -- For delivering multiple doses to a large (consistent!) area
        - MUST display to the user, for this "continuous dose"; 
            - UL delivered
            - Dose timer
            - Chosen dose time
            - Chosen dose intensity
            - Chosen (calculated) UL
            - Measured dose intensity
            - Measured dose voltage / PSU duty cycle
    - "FREE" -- For determining the dose settings for a region
        - MUST display to the user, for this "continuous dose"; 
            - UL delivered
            - Dose timer
            - Chosen dose intensity
            - Measured dose intensity
            - Measured dose voltage / PSU duty cycle
- MUST have full functionality when operating off of a USB-C PD3.2 compatible
  charger, that implements the 20V (SPR) profile
- MUST limit a "continuous dose" to 150UL
- MUST sense the delivered current to within ±1μA at all times 
- MUST support a dose time ≤ 600s with granularity of ≤ 10ms
    - NOTE: This limit also applies to "FREE" running mode (device may stop
      delivering a "FREE" dose above this time limit", to allow a 16-bit timer
      to be used)
- MUST support a dose strength ≤ 2.0mA with granularity ≤ 1μA

## FUNC-001: Shall be able to deliver a current ≤ 2.0mA
### Decision
Through the dose connector (USER-001), into the skin.
### Context
For a ["very deep terminal hair"](https://www.scd31.com/posts/diy-hair-electrolysis-machine) 
the recommended *max* dose is 60UL = 2mA * 3s = 6mC (assuming infinite slew rate)!
### Consequences
Assuming an absolute max of 15kOhm skin/etc resistance (based on the same
source as above dosage), achieving 2mA will require up to 30V (matches with
other designs that also exist, usually use about 20-40V), this could be
achieved with a voltage-controlled charge pump or similar.
### Verification
1. Construct a harness to go into the dose connector
    - Construct one with a 5kOhm resistor
    - Construct one with a 15kOhm resistor
2. In "FREE" mode set the dose to the appropriate amount
    - Test with 0.5mA
    - Test with 2.0mA
3. Short the foot-pedal connector


## SFTY-001: Shall implement over-current protection (OCP) at 10mA.
### Decision
An OCP event will be classified by lasting ≥ 1ms.
### Context
I don't want to barbecue myself :(.
### Consequences
SFTY-002. 
Firmware design may also be affected as it should probably raise an error that
must be cleared by the user.
### Verification
TODO!!

## SFTY-002: OCP shall not require involvement of programmable components. 
### Decision
Shouldn't use the stm32 to implement OCP.
### Context
SFTY-001, I *still* don't want to barbecue myself :(
### Consequences
Possible board-level implementations may include 

## SFTY-003: System shall self-verify foot pedal & connector/probe connector correctness
### Decision
### Context
Due to USER-001 & USER-002.
### Consequences

## SFTY-004: Shall implement dose limit (OEP) at 150UL (15mC).
### Context
Tolerance of +-20UL.
An OEP event will be classified by lasting ≥ 1ms for a single "continuous dose".
### Consequences
SFTY-002. 
Firmware design may also be affected as it should probably raise an error that
must be cleared by the user.
### Verification
TODO!!









## USER-001: Shall contain a 2-Pin JST PA header for probe & contact
### Context
Getting the polarity of this wrong could result in increased scarring -- two
similar but separate connectors for the probe and contact could cause
confusion.

*Increased scarring as the usual reaction path would be:
Electrons + 2H₂O (liquid) + 2NaCl (dissolved) → 2NaOH (sodium hydroxide) + H₂ (hydrogen gas) + Cl₂ (chlorine gas) + Heat
(to produce our wanted NaOH lye solution). But flipping the polarity would give you:


## USER-002: Shall contain a 2-Pin JST PA header for foot pedal
### Decision
### Context
Convenient for BOM if USER-001 is true.
### Consequences
Need to

### External Interfaces
- MODE and dose setting selection must be done through a digital interface
    - MUST strictly use a single knob and button combination
- MUST contain a latching E-Stop that must cut power to the probe within 1ms,
  regardless of MCU state
- MUST contain a single pushbutton to begin the dose in "DOSE"
  mode, and to run the dose for "FREE" mode
- MUST contain a single 2-pin connector to connect a foot pedal or other
  external trigger
- MUST contain a USB Type-C port -- for power via PD as per above
- TODO: MUST have a single XXX type connector for connecting to the probe



#### Programming Requirements (for all programmable logic)
- Any programmable logic must be programmable in-circuit, excluding a
  designated STM32 master that must be accessible via "debug port" and
  "programming interface"
    - "debug port" MUST expose SWD, nRST and use bluesat-standard 6 pin 1.27mm
      pitch connector
    - "programming interface" MUST expose a USB connection to program master
      (STM32 DFU), solder jumper footprint between nBOOT and GND (shortable
      with tweezers)
