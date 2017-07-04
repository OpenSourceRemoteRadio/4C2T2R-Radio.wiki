# Welcome to the 4C2T2R-Radio wiki!
# Update in progress
# Overview

4C2T2R-Radio design was developed to implement the complete remote radio head solution. Key technical features for 4C2T2R Radio is listed out below

* Number of Antenna – 2
* IQ Bit width – 15I, 15Q
* Two CPRI links each @ 4.9152 Gbps
* Number of AxC – 4 per CPRI
* JESD Lane Rate (TX/RX) – 4.9152Gbps/Lane
* ADC/DAC/DSP Clock – 491.52MHz
* Instantaneous Band Width (IBW)– 80MHz
* Fixed Bandwidth Support 20 MHz

## Architecture Details

The downlink and uplink architecture is implemented using DSP Builder. Downlink is implemented as 4C2T module and Uplink is implemented as two 4C1R modules connected in parallel.

## 4C2T Downlink

The Downlink architecture includes the following sub modules.
* Power meter and gain block
* LDUC
* HDUC stage 1 and 2
* Blind CFR
* DPD
* DPD clipper

The following figure details the Architecture Details of the 4C2T-Downlink

![Downlink](https://github.com/OpenSourceRemoteRadio/4C2T2R-Radio/blob/master/doc/images/downlink_4c2t.png)

## Power meter and gain block

Power meter block is used in the downlink line up at different points to measure the power level of the signals to be transmitted, in order to meet the transmission requirements. Power meter is followed by a gain block which enables the power level changes and adjusts the power of the signals to the optimum value.

![Power meter](https://github.com/OpenSourceRemoteRadio/4C2T2R-Radio/blob/master/doc/images/powermeter.png)

Power meter splits the input IQ concatenated data in to I and Q components and finds I2+Q2, that is, instantaneous power. There is a peak detector block to find the highest peak in a signal over a defined period and accumulator block to find the accumulated value of the signal. This enables calculation of Peak to Average Power Ratio(PAPR).

![Gain Block](https://github.com/OpenSourceRemoteRadio/4C2T2R-Radio/blob/master/doc/images/gainblock.png)

Refer the block diagram of gain block. Gain block simply multiplies each antenna carrier with corresponding gain value.

## LDUC

LDUC stage includes channel filter and two interpolating FIRs for up conversion of the signal to be transmitted.

![LDUC](https://github.com/OpenSourceRemoteRadio/4C2T2R-Radio/blob/master/doc/images/lduc.png)

Channel filter in DUC is 87 tap single rate FIR filter. The data rate at which it operates is at 30.72Msps. The input data is I and Q multiplexed and the data arrives for every 16 clocks of 491.52 MHz clock cycle.The two interpolating FIRs have 33 taps ,16 channels and interpolation factor 2.

## Complex Mixer

The mixer stage includes, IQ splitter, complex mixer with NCO tuning and a summer. The IQ splitter splits the IQ multiplexed data in the LDUC output to I and Q. and passes on to the complex mixer with NCO tuning.

![Complex Mixer](https://github.com/OpenSourceRemoteRadio/4C2T2R-Radio/blob/master/doc/images/complexmixer.png)

Complex mixer mixes the I and Q data with suitable NCO frequencies so that data from different channel gets distributed in the available instantaneous band width.

## HDUC stage 1 and 2

![HDUC stage 1](https://github.com/OpenSourceRemoteRadio/4C2T2R-Radio/blob/master/doc/images/hduc1.png)

HDUC is implemented as two interpolating FIRs which up convert the signals. The first stage DUC has FIR with 17 taps and the second DUC stage has 15 taps.

![HDUC stage 2](https://github.com/OpenSourceRemoteRadio/4C2T2R-Radio/blob/master/doc/images/hduc2.png)

## Blind CFR

CFR checks for the peaks and spikes in the signals to be transmitted and makes sure that there are no spikes or peaks above the desired level. Blind CFR uses algorithms which facilitates an efficient implementation with less number of multipliers. The CFR algorithm in Blind CFR detects the peaks by comparing the modulated signal amplitude against a threshold user-defined value. The peak detection triggers the cancellation pulse allocation, which computes the difference between the signal peak and the peak value. Based on this difference, a scaling factor is calculated. In turn a cancellation Sinc pulse is generated based on the scaling factor. Finally, the subtraction of the generated cancellation pulse from the incoming time-aligned signal suppresses the peak value.

## DPD

DPD forward path digitally pre-distorts the signals to be transmitted so that the output of the PA remains linear. The DPD forward path implementation is basically a FIR structure, where each tap represents a memory term in the DPD model. Each tap consists of a complex multiplier that multiplies the transmit data to a coefficient.

![DPD](https://github.com/OpenSourceRemoteRadio/4C2T2R-Radio/blob/master/doc/images/dpd.png)

A single Look Up Table (LUT) associated to each memory term stores the coefficients. The address generator block calculates the input data magnitude and uses it as an index value to map and access the LUT elements, which are indexed per the dynamic range of the input. DPD is followed by a DPD clipper module.

![DPD Clipper](https://github.com/OpenSourceRemoteRadio/4C2T2R-Radio/blob/master/doc/images/dpdclipper.png)

## 4C2R Uplink

The uplink 4C2R is implemented by two replicas of 4C1R line up in parallel.

![4C2R Uplink](https://github.com/OpenSourceRemoteRadio/4C2T2R-Radio/blob/master/doc/images/uplink_4c1r.png)

The Uplink architecture is split into the following sub modules.

* DC Blocker
* Gain block and power meter
* NCO
* Complex Mixer

## Power meter and gain block

After the DC blocking the received signal is monitored by the power meter. Power meter block is used in the uplink line up at different points to measure the power level of the received signals to meet the requirements. Power meter is followed by a gain block which enables the power level changes and adjusts the power of the signals to the optimum value.

## DDC

The gain block output is then fed to DDC block. DDC block includes a decimating filter with 15 taps followed by another decimating filter with 17 taps. The down converted signal is then fed to the complex mixer stage.

## Complex Mixer Stage

In the Uplink side, complex mixer does the reverse operation of that done in the downlink side. Here the incoming signal data of different channels will be distributed along the instantaneous bandwidth. Complex Mixer with NCO tuning, frequency shifts the data from all channels to the center frequency and aligns. The Mixer stage output is again down converted by decimating filters and after down conversion, these signals are fed to the channel filter stage.

## Channel Filter

Channel filter in DDC is 87 tap single rate FIR filter. The date rate at which it operates is at 30.72Msps. The input data is I and Q multiplexed and the data arrives for every 16 clocks.

## Tools and Tool versions used in developing this design

* Quartus, 15.1.0 Build 160
* DSP Builder, 15.1.0.47

## Resource usage

The resource usage for the various DSPBA design blocks targeted to Arria 10, 10AS066N3F40E2SGE2 is

| Resource | Resource usage |
| --------------------- | --------------------- |
| LUT| 65680 |
| Registers - Total| 192564 |
| LABs| 13935 |
| Multipliers| 716 |
| DSP Blocks| 464 |
| ALMs| 84592 |

## FMAX

| Clock domains | Fmax(MHz) | Target frequency |
| ------------------ | ------------------ | ------------------ |
| 4C2T2R | 492.13MHz | 491.52MHz |

## System Integration

System integration where 4C2T2R radio can be plugged in is depicted below.

![System Integration](https://github.com/OpenSourceRemoteRadio/4C2T2R-Radio/blob/master/doc/images/system_integration.jpg)

The Valid and Channel signals will be filled by HPS through local bus. Whereas The Data will be filled by the HPS from DDR3 to Pattern FIFO through MSGDMA interface. MSGDMA is interfaced with DSPBA via Avalon streaming interface. While filling data at FIFO, Avalon ST data is converted as Avalon MM data. A control logic will be there in DSPBA to read the data from FIFO, based on Valid and channel information present in the Pattern Buffer. Finally, the Valid, channel and Data all together aligned and sent to DUC. The Data, Valid and Channel information from DUC is bit combined and sent to uplink line up. The Data, Valid and Channel information from the output of uplink module is fetched to HPS through MSGDMA interface and validated.







