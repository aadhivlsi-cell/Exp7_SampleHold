23EVC31    /    EXPERIMENT 7    /    SAMPLE AND HOLD CIRCUIT

Run in eSim on Windows

1. Extract All into a new folder called Exp7_SampleHold.
2. In eSim, use Open Project. Select the folder containing
   Exp7_SampleHold.proj, then select Exp7_SampleHold in the sidebar.
3. Click Simulation directly below KiNg. Skip conversion for this run.
4. Select vin, clk and vout. Click Plot. Use separate plots to compare
   the traces. Zoom to 0 to 1 ms to see one input cycle with ten samples.
   The optional hold trace is the voltage across capacitor C1.

Circuit

The page 44 drawing uses two voltage followers. U1 buffers VIN, Q1 is
a four-terminal NMOS with its substrate grounded, and C1 stores the
voltage. R1 leads from C1 to pin 3 of U2. Both LM741 models have pin 6
connected to pin 2, pin 7 at +12 V and pin 4 at ground.

While CLK is high, Q1 conducts and C1 tracks the buffered input. When
CLK is low, Q1 opens and C1 retains the last sampled voltage. U2 buffers
this voltage. Compare VIN with VOUT during the shaded intervals of the PDF.
From 55 to 95 us the input rises by 0.447 V but VOUT stays near 6.615 V.

The manual specifies 5 ms duration and 10 us maximum step on page 47.
The models and values below were selected for this simulation. The input
stays between 4 and 8 V to operate on a single +12 V supply.

Input V1       6 V DC offset, 2 V peak, 1 kHz sine
Control V2     0 and 12 V, 10 kHz, nominal 50 percent duty, starts high
Supply V3      +12 V
C1             10 nF
R1             1 kilohm
U1, U2         FOSSEE eSim LM741
Q1             Integrated NMOS model for this simulation

Only if you edit the schematic and use KiNg again

  Analysis > Transient
      Start Time        0    sec
      Step Time        10    us
      Stop Time         5    ms
  Choose the units in the dropdowns. A blank or zero step or stop time
  causes the TSTEP error. Saved values are included in the XML file.

  Source Details
      v1  sine     6, 2, 1000, 0, 0
      v2  pulse    12, 0, 50u, 100n, 100n, 49.9u, 100u
  Pulse fields are initial voltage, pulsed voltage, delay, rise time,
  fall time, pulse width and period. The low pulse starts at 50 us.

  Subcircuits
      xu1 and xu2    select the included lm_741 folder
      xq1            select the included sh_nmos folder
  Browse to these folders if eSim asks for the models. Then click
  Convert and Simulation. Conversion may reset the numerical integration
  options used in the preconfigured netlist.

Results

Exp7_Results.pdf      Circuit and waveform sheet for printing
Waveforms.csv         Time in seconds and all four voltages
Hold_Readings.csv     Measurements 55 and 95 us into each clock cycle
Exp7_SampleHold.cir   Netlist from the eSim KiCad netlister
Exp7_SampleHold.cir.out   Ready-to-run Ngspice netlist

Simulation checks used KiCad 10.0.8, the eSim project validator, netlister,
converter fields and plot reader, and Ngspice 44.2. The source and timing
fields were checked headlessly with PyQt5 compatibility imports. The
Windows desktop was not accessed.

Model source and license

FOSSEE eSim team, IIT Bombay
https://github.com/FOSSEE/eSim/tree/master/library/SubcircuitLibrary/lm_741

lm_741.sub, npn_1.lib and pnp_1.lib are supplied in source form under the
GNU GPL v3. See LICENSE. On 25 December 2026, a local path comment was
removed and the closing parenthesis of each transistor model was marked
as a continuation line. Device parameters and model topology are unchanged.
