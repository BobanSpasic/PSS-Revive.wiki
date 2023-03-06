## OPU 2-op FM engine ## 
The sound engine of the PSS-x80 keyboards consists of two ICs: OPU (YM3420BF - 2-OP FM engine) and RYP7 (YM3419AD or YM3419BF - drum samples engine).  
Apart from PSS-x80, the OPU is also used in Yamaha DSR-500, Yamaha PSR-36 and Yamaha PSR-16, where the PSR-16 uses the YM3420AD version.  
More info on Yamaha chips: http://dtech.lv/techarticles_yamaha_chips.html  

PSS-480 and PSS-580 are 49-keys keyboards without a Pitch bend wheel and without drum pads. No MIDI Thru port.  
PSS-680 and PSS-780 are 61-keys keyboards with a Pitch bend wheel and with drum pads. MIDI Thru port available.

## Software differences between the PSS-x80 keyboards ##

PSS-480, PSS-580 and PSS-680 share the same voice and style lists.  
PSS-780 has the same voices, but with different order. The styles of the PSS-780 are different from the other 3 models.
The lists are available as a [PDF](https://github.com/BobanSpasic/PSS-Revive/blob/main/doc/PSS_voice_style_lists.pdf) in the [doc](https://github.com/BobanSpasic/PSS-Revive/tree/main/doc) directory. 

## Hardware test mode ## 
Hold down the B5 and C6 keys at turning the power switch on.
The tests E1 through E3 will be performed:
- E1 - ROM check
- E2 - Internal RAM check
- E3 - RAM (IC6 - SRAM) check

At the end, the model and version will be displayed, something like "480 04" which means PSS-480, revision 04.
If a test passes, the next test will be executed. If any of the tests fails, the message "NG" (No good) for the particular test will be displayed.

After the test are finished, you can check all the keys and switches for functionality - every key and switch will produce a tone.  
To go out of the Test mode, you need to turn your keyboard off and on again.