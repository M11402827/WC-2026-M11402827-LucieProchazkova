# Wireless Communications Lab8
###### tags: `Wireless Communications`

## :notebook_with_decorative_cover: Lab 8: Channel Models and KPM Observation

## 1. Lab Objectives

Lab 7 established the gNB–RIC–KPM xApp pipeline using the rfsimulator's default "perfect channel," where the UE always receives a full-strength signal. This lab enables the channel model feature built into the OAI rfsimulator on the same pipeline. You will use telnet to adjust channel quality in real time, then use the same KPM xApp as in Lab 7 to observe which metrics change as the channel improves or degrades, and which do not.

After completing this lab, you should be able to:

- Use telnet to inspect and modify OAI rfsimulator channel model parameters.
- Identify which side and which model to modify to affect the transmission direction you want to observe.
- Use KPM MCS distribution histograms to identify evidence of channel quality changes in the data plane.
- Explain why PRB utilization alone cannot determine channel quality or throughput, extending the discussion of evidence boundaries in Lab 7.
- This lab assumes you have completed Lab 7, have a working OAI + FlexRIC environment, have added the e2_agent block to the gNB configuration, and have already built the KPM xApp.

## 2. Files Produced in This Lab

- lab8-artifacts/gnb.log	gNB: E2 Agent, channel model, and telnet initialization.
- lab8-artifacts/ue.log	UE: PDU session establishment and PHY-layer SINR statistics.
- lab8-artifacts/xapp-kpm-good.log	KPM subscription and measurements under good channel conditions.
- lab8-artifacts/xapp-kpm-bad.log	KPM subscription and measurements under bad channel conditions.

## 3. Prerequisites

- Completed Lab 7:	gNB/UE/RIC/KPM xApp all work correctly	Your own Lab 7 results
- telnet client:	Required	which telnet
- OAI telnetsrv library:	Not built by default; requires a one-time additional build	See Section 3.2

## 4. Start the System

`ip -br addr show oaitun_ue1`

Record the UE IP address; you will need it later:

![UE IP address](images/ip.png)<br>

*Figure: UE IP address*

## 5. Submission Format

Every question requires screenshots and a brief explanation.

## 6. Task 1: Confirm the Channel Models Are Active — 15 points

![Port](images/9090.png)<br>

*Figure: Configured telnet port 9090*

![Port1](images/9091.png)<br>

*Figure: Configured telnet port 9091*

#### gNB side — telnet port 9090

- Model index in use by the gNB (port 9090, owner = rfsimulator) = `1`
- Model name = `rfsimu_channel_ue0`
- Current noise_power_dB = `-60`

#### UE side — telnet port 9091

- Model index in use by the UE (port 9091, owner = rfsimulator) = `0`
- Model name = `rfsimu_channel_enB0`
- Current noise_power_dB = `-60`

- Short answer: The same channelmod_rfsimu.conf defines both rfsimu_channel_enB0 and rfsimu_channel_ue0, but only one model on each side is marked owner: rfsimulator. What does this tell you about how the channel models are applied to the uplink and downlink directions?

Because the two channel models are applied to receive direction, so the gNB receives uplink transmissions, so it uses `rfsimu_channel_ue0`, which is model 1. The UE receives downlink transmissions, so it uses `rfsimu_channel_enB0`, which is model 0.

## 7. Run the Good-Channel KPM Measurement (data collection, not graded)

## 8. Task 2: Good-Channel KPM Evidence — 20 points

![9090](images/21.png)<br>

*Figure: KPM Evidence*

![9090](images/SNIR.png)<br>

*Figure: SINR Evidence*

- SINR in the UE log = 42.6 dB
- Peak DRB.UEThpDl received by KPM during this period = 14613.02 kbps
- Corresponding RRU.PrbTotDl = 68 %
- Corresponding DRB.RlcSduDelayDl = 71727.94 μs

- Short answer: What channel quality would you expect from this SINR value? Is that expectation consistent with the throughput and PRB utilization reported by KPM?

Because the SINR is 42.6 dB and indicates good channel quality with very little interference or noise. The UE reached a high downlink throughput of 14613.02 kbps and using 68% of the available downlink PRBs.

## 9. Degrade the Channel and Measure Again (data collection, not graded)

## 10. Task 3: Bad-Channel KPM Evidence and Comparison — 30 points

![9091Bad](images/16.png)<br>

*Figure: Bad-Channel KPM Evidence*

![9090Bad](images/SNIR1.png)<br>

*Figure: Bad-channel SINR Evidence*

#### Basic comparison table — 14 points

| Metric | Good channel (Task 2) | Bad channel |
|---|---:|---:|
| `noise_power_dB` set via telnet | `-60 dB` | `-5 dB` |
| SINR in the UE log | `42.6 dB` | `10.6 dB` |
| Peak `DRB.UEThpDl` | `14613.02 kbps` | `5592.20 kbps` |
| `RRU.PrbTotDl` | `68 %` | `68 %` |
| `DRB.RlcSduDelayDl` | `71727.94 μs` | `329147.30 μs` |

The bad-channel lower performance, because the SINR dropped from 42.6 dB to 10.6 dB and downlink throughput changed from 14613.02 kbps to 5592.20 kbps and the RLC downlink delay changed from 71727.94 μs to 329147.30 μs. The `RRU.PrbTotDl` remained at 68%, showing that similar PRB does not mean similar throughput.

#### Shift in the MCS distribution — 16 points

- Good channel: bin with the largest count (BinZ) = —, approximate count =  —
- Bad channel: bin with the largest count (BinZ) =  —, approximate count =  —
- In the bad-channel log, which bins have counts at least ten times those of the same bins in the good-channel log?
- List the bin numbers:  —

This was not measured. The CARR.PDSCHMCSDist was not available in the generated KPM logs. Ihe OAI v2.4.0 gNB KPM implementation showed that this measurement is not implemented by the gNB, so the requested MCS-bin comparison could not be performed with this build. But the channel degradation is visible in the available measurements: UE SINR changed from 42.6 dB to 10.6 dB and the DRB.UEThpDl changed from 14613.02 kbps to 5592.20 kbps and DRB.RlcSduDelayDl changed from 71727.94 μs to 329147.30 μs.

## 11. Task 4: Why PRB Utilization Alone Cannot Explain the Throughput Drop — 20 points

- Good channel: DRB.UEThpDl ÷ RRU.PrbTotDl = 14613.02 ÷ 68 = 214.90 kbps per 1% PRB utilization
- Bad channel: DRB.UEThpDl ÷ RRU.PrbTotDl = 5592.20 ÷ 68 = 82.24 kbps per 1% PRB utilization
- Ratio (good ÷ bad) ≈ 214.90 ÷ 82.24 ≈ 2.61 times

Short answers:

- What incorrect conclusion might someone draw by looking only at RRU.PrbTotDl, given that the good-channel and bad-channel values are actually very close?

If we look only at RRU.PrbTotDl, we conclude that the good and bad channels perform the same 68% of the available downlink PRBs. But this is not truw, because the achieved throughput is lower.

- Which field or fields contain the evidence that distinguishes the two channel conditions?

The parameters: SINR changed 42.6 dB to 10.6 dB, throughput changed 14613.02 kbps to 5592.20 kbps and RLC delay changed from 71727.94 μs to 329147.30 μs.

- Which conclusion from Lab 7 is being demonstrated again here in a different situation?

Here is the same conclusion from Lab 7, because the PRB utilization alone does not determine throughput. 

## 12. Task 5: What This Experiment Demonstrates, and What It Does Not — 15 points

| Statement | Supported by this experiment? | Your evidence |
|---|---|---|
| Increasing `noise_power_dB` degrades the quality of the downlink signal received by the UE | Yes | noise_power_dB changed `-60 dB` -> `-5 dB`, UE SS-SINR changed `42.6 dB` -> `10.6 dB`. |
| This experiment proves that a weaker signal in the real world will always cause exactly the same proportional drop in throughput | No | It only demonstrate the behavior of this simulation. |
| `RRU.PrbTotDl` alone can determine whether channel quality is good or bad | No | `RRU.PrbTotDl` ->`68%` but the throughput dropped from `14613.02 kbps` to `5592.20 kbps` and SINR dropped from `42.6 dB` to `10.6 dB` |
| This AWGN channel model simulates real-world multipath fading | No | We changed only `noise_power_dB`. Multipath fading was not used.|

- Short answer: Besides noise_power_dB, which parameter names appear in the help text for channelmod modify? Why were they not used in this experiment?

These paraeters appear in the help text: `noise_power_dB`, `channelmod modify` -> `riceanf`, `aoa`, `randaoa`, `ploss`, `offset` and `forgetf`. They were not used because this experiment was designed to isolate the effect of changing the noise level while keeping the other channel characteristics unchanged.