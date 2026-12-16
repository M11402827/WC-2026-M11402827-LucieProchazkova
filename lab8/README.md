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

## 4. Start the System and Collect Data

## 5. Submission Format

## 6. Task 1: E2 Setup and gNB Identity — 25 points

### Step 1: Read the configured identity — 8 points

![Configured identity](images/configured_identity.png)<br>

*Figure: Configured identity*

- `gNB_ID (hexadecimal) = 0xe00`
- `MCC = 208`      `MNC = 99`
- `Near-RT RIC IP = 127.0.0.1`
- `SM library path = /usr/local/lib/flexric/`
- `gNB_ID in decimal = 3584`

Briefly answer: how do a hexadecimal gNB ID and a decimal RIC Node ID identify the same gNB?

The hexadecimal gNB ID is `0xe00` and tthe decimall RIC Node ID is `3584` and they identify the same gNB because they are the same numerical value only represented in 