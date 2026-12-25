# Sample and hold circuit in eSim

**23EVC31 · Mixed Signal IC Laboratory · Experiment 7** · [All 7 eSim projects and results](https://github.com/aadhivlsi-cell/Exp3_ADC/blob/main/eSim-Mixed-Signal-IC-Lab.md)

An NMOS switch charges a 10 nF capacitor between two LM741 buffers. A 10 kHz clock samples a 1 kHz sine wave.

[Download project ZIP](https://github.com/aadhivlsi-cell/Exp7_SampleHold/archive/refs/heads/main.zip) · [Circuit, waveforms and results](Exp7_Results.pdf) · [Simulation data](Waveforms.csv)

## Run the simulation

1. Extract the ZIP. Rename the folder containing `Exp7_SampleHold.proj` to `Exp7_SampleHold` so the folder and project names match.
2. In FOSSEE eSim, choose **Open Project** and select that folder.
3. Select the project in the sidebar and click **Simulation**. The Ngspice netlist is ready, so skip KiNg for the first run.
4. Select `vin`, `clk`, `hold`, `vout` and click **Plot**.

Zoom to the first millisecond. Find ten sampling intervals and compare the capacitor voltage with the buffered output.

[Editable KiCad schematic](Exp7_SampleHold.kicad_sch) · [Ngspice netlist](Exp7_SampleHold.cir.out) · [Setup and model notes](README.txt)

## More eSim experiments

- 3 · [2-bit flash ADC](https://github.com/aadhivlsi-cell/Exp3_ADC)
- 4 · [4-bit binary-weighted DAC](https://github.com/aadhivlsi-cell/Exp4_DAC)
- 5 · [LM741 voltage follower](https://github.com/aadhivlsi-cell/Exp5_LM741)
- 6 · [Non-inverting Schmitt trigger](https://github.com/aadhivlsi-cell/Exp6_Schmitt)
- 8 · [Waveform sampling and reconstruction](https://github.com/aadhivlsi-cell/Exp8_Sampling)
- 9 · [PWM LED dimmer](https://github.com/aadhivlsi-cell/Exp9_PWM)
