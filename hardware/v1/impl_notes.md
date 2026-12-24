# Overview

## Boost Converter


## Current controller

- We *should* be able to use SMCR.SMS = 6 (TRGI starts counter) in combination
  with one-pulse-mode (OPM clears counter enable CEN, TRGI w/ SMS 6 *I think*
  sets it)
    - https://community.st.com/stm32-mcus-products-25/general-purpose-timers-what-are-the-options-for-one-pulse-slave-mode-trigger-15090 seems to be the case on the stm32??


OPAMPOUT --> CNTL

## Analog Connectivity

- OPA1
    - OUT: PA3
    - IN+: PB15, PB0
    - IN-: PB11, PA6
- OPA2
    - OUT: PA2
    - IN+: PB14, PA7
    - IN-: PB10, PA5
- OPA3
    - OUT: PA1
    - IN+: PB13
    - IN-: PB2 (BOOT1!!!)
- OPA4
    - OUT: PA0
    - IN+: PB12
    - IN-: PB1

- DAC1 OUT: PA4
- DAC2 OUT: PA5

## Digital Connectivity

Assuming results from Analog connectivity section...

- TIM1 ETR's:
    - PA12
- TIM2 ETR's:
    - PA15

- TIM2 channels:
    - PB10 (Already used for CUR_IM1)
    - PB11
    - PA15 (Already used for ETR)
    - PB3

## Debugging / Programming MCU

- Relatively inexperienced with WCH but...
    - For USB in-system prog we'll have to use https://github.com/ch32-rs/wchisp
    - For debugging we can use https://github.com/ch32-rs/wlink
        - The protocol they run over the "SWD" pins is NOT the same as ARM SWD!
