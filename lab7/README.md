# Wireless Communications Lab7
###### tags: `Wireless Communications`

## :notebook_with_decorative_cover: Lab 7: O-RAN Near-RT RIC and xApp

## 1. Lab Objectives

This lab ends when you have compared KPM values across three traffic conditions. It does not cover RAN control: no xApp in this lab changes the scheduler or any resource allocation. Task 5 asks you to prove that from your own evidence.

After this lab you should be able to:

Distinguish the E2 and E42 interfaces, and name which component sits at each end.
Prove from both sides that E2 Setup completed.
Trace one identity value from the gNB configuration to the RIC and to the xApp.
Distinguish an advertised capability, a received measurement, and a control action.

## 2. Files Produced in This Lab

All four logs come from the same session.

File	Purpose
- lab7-artifacts/ric.log	    - Near-RT RIC: E2 Setup reception, accepted RAN Functions.
- lab7-artifacts/gnb.log	    - gNB: E2 Agent initialization, E2 Setup transmission and response.
- lab7-artifacts/xapp-hw.log 	 - Hello World xApp: E42 Setup and E2 node discovery.
- lab7-artifacts/xapp-kpm.log	 - KPM xApp: subscription and measurement reports.

## 3. Prerequisites

This lab follows the default procedures documented by OAI and FlexRIC, so each tool runs from its own directory: the OAI gNB and UE from cmake_targets/ran_build/build, and the FlexRIC RIC and xApps from openair2/E2AP/flexric.

Every code block starts with cd ~/openairinterface5g aand walks to the directory it needs. Copy each block whole and it will work; do not paste just one line of it.

Logs always go to lab7-artifacts/ in the OAI root. Because both working directories are three levels below the root, the log paths inside the blocks are all ../../../lab7-artifacts/.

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

The hexadecimal gNB ID is `0xe00` and tthe decimall RIC Node ID is `3584` and they identify the same gNB because they are the same numerical value only represented in two different number formats.

### Step 2: gNB-side evidence — 8 points

![gNB-side evidence](images/gnb_side_evidence.png)<br>

*Figure: gNB-side evidence*

- E2 Agent initialization: RIC address and port = `127.0.0.1`, `36421`
- Line showing E2 SETUP-REQUEST tx = line `134`
- Line showing E2 SETUP RESPONSE rx = line `135`

- Submit one screenshot showing both the tx and the rx line. Briefly answer: from the gNB's point of view, what do tx and rx mean here?

The `tx` means the gNB transmittedd the E2 Setup Request to the Near-RT RIC and `rx` meaens the gNB received the E2 Setup Response from the Near-RT RIC. The presence of both lines shows that the request was sent and a response received.

### Step 3: RIC-side evidence and why both sides are needed — 9 points

![RIC-side evidence](images/ric_evidence.png)<br>

*Figure: RIC-side evidence*

- RIC E2 SETUP-REQUEST received = line `16`
- PLMN reported by the RIC = `208.99`
- Node ID reported by the RIC = `3584`
- RAN type reported by the RIC = `ngran_gNB`
- One accepted RAN Function = `ID 2 — ORAN-E2SM-KPM`

| E2 Setup event | Which log proves it | What it establishes |
|---|---|---|
| gNB transmits E2 Setup Request | `gnb.log`, line `134` | gNB sent an E2 Setup Request toward the Near-RT RIC |
| RIC receives E2 Setup Request | `ric.log`, line `16` | near-RT RIC received and identified the gNB |
| RIC accepts advertised RAN Function(s) | `ric.log`, lines `17–24` | RIC accepted the Service Models/RAN Functions advertised by the gNB, including KPM |
| gNB receives E2 Setup Response | `gnb.log`, line `135` | gNB received the RIC's E2 Setup Response, confirming completion of the E2 Setup exchange |

1. Does the Node ID match the decimal value computed in Step 1? What does that prove?

   Yes, it is, because the RIC reports `Node ID 3584`, which is the same as the decimal conversion of the configured `gNB_ID = 0xe00` which proves that the gNB identified by the RIC is the same gNB configured in the OAI configuration file.

2. Why is the gNB-side `tx` line alone not sufficient to prove that E2 Setup completed?

   Because the `tx` line only proves that the gNB transmittted the request. The completion requires evidence that the RIC received and processed the request and that the gNB received the E2 Setup Response.

## 7. Task 2: E42 Setup and E2 Node Discovery — 15 points

![E2 Node Discovery](images/node.png)<br>

*Figure: E2 Node Discovery*

- Connected E2 nodes = `1`
- `nb_id` reported by the xApp = `3584`
- Supported RAN Function IDs = `2, 3, 142, 143, 144, 145, 146, 148`

1. Does the xApp `nb_id` match the RIC Node ID from Task 1? Which three places does this value appear in?

   Yes, it does match, because the xApp is `nb_id = 3584`, which matches the RIC Node ID `3584` and the gNB ID `0xe00` and the same gNB identity therefore appears in these three places: `gNB_ID = 0xe00`, `Node ID = 3584` , `nb_id = 3584`.

2. The xApp connects to the RIC, not directly to the gNB. Why? Name the interface at each end.

   Because the xApp connects to the Near-RT-RIC, because the RIC acts as the intermediary between xApps aand E2 nodes. The xApp communicates with the RIC through the E42 interface and the gNB communicates with the RIC through the E2 interface.

## 8. Run One KPM Measurement Session (data collection, not graded)

## 9. Task 3: KPM Subscription and Indication — 20 points

### Step 1: Subscription evidence — 10 points

![E2 Node Discovery](images/kpm1.png)<br>

*Figure: E2 Node Discovery*

- RAN_FUNC_ID used = 2
- Which Service Model is that ID? = ORAN-E2SM-KPM

1. Briefly answer: in Task 1 the RIC accepted this RAN Function during E2 Setup. What does the subscription here add that E2 Setup did not already prove?

Because the subscription adds evidence that the xApp actively requested KPM measurements and that the RIC accepted that request and the earlier E2 Setup only proved that the gNB advertised and the RIC accepted support for the KPM RAN Function; it did not prove that an xApp had subscribed to receive periodic KPM reports.

### Step 2: KPM Indication evidence — 10 points

![E2 Node Discovery](images/kpm2.png)<br>

*Figure: KPM Indication evidence*

- KPM ind_msg = 22
- UE ID type = gNB, amf_ue_ngap_id = 2
- DRB.UEThpDl = 26925.74 [kbps]
- DRB.UEThpUl = 154.06 [kbps]

1. What does the arrival of a KPM Indication prove that a Subscription Response alone does not?

The Subscription responsee proves that the the xApp's KPM subscription request was accepted. The incoming of a KPM ind_msg proves that the gNB is generating KPM measurements and that the measurement report got the xApp through the Near-RT RIC.

2. Which two KPI values did you pick, and what does each measure?

I picked:
- DRB.UEThpDl = 26925.74 kbps measures the UE downlink throughput on the Data Radio Bearer
- DRB.UEThpUl = 154.06 kbps measures the UE uplink throughput on the Data Radio Bearer

## 10. Task 4: Idle, DL and UL Comparison — 25 points

### Step 1: The three-condition table — 10 points

| Condition | `DRB.UEThpDl` | `DRB.UEThpUl` | `RRU.PrbTotDl` | `RRU.PrbTotUl` | Report number |
|---|---:|---:|---:|---:|---:|
| Idle | `0.00 kbps` | `0.00 kbps` | `0 %` | `0 %` | `3` |
| DL (`-R`) | `26925.74 kbps` | `154.06 kbps` | `23 %` | `2 %` | `22` |
| UL (no `-R`) | `529.03 kbps` | `21552.25 kbps` | `1 %` | `93 %` | `52` |

![Idle](images/idle.png)<br>

*Figure: Idle*

### Step 2: Downlink evidence — 6 points

![Downlink](images/dl.png)<br>

*Figure: Downlink*

Measuring: 20.7 Mbit/s

### Step 3: Uplink evidence — 6 points

![Uplink](images/ul.png)<br>

*Figure: Uplink*

Measuring: 12.6 Mbit/s

### Step 4: Comparison — 3 points

So during the idle condition, both UE throughput values and both PRB utilization values are zero, during the downlink condition, `DRB.UEThpDl` changes, reaching `26925.74 kbps` in report `22` and `DRB.UEThpUl` remains smaller, during the uplink condition, `DRB.UEThpUl` changes most, reaching `21552.25 kbps` in report `52`, while `DRB.UEThpDl` remains smaller. The opposite direction going back is not zero because acknowledgements and control signalling use the opposite direction and the KPM throughput values do not have to be equal to the iperf3 throughput values because they are measured at different layers and over different time window.

## 11. Task 5: Assemble the Procedure and Find Its Boundary — 15 points

Draw a Message Sequence Chart with three lifelines, in this order:

KPM xApp        Near-RT RIC        gNB (E2 Agent)
Include these messages in the correct order and direction:

E2 Setup Request
E2 Setup Response
E42 Setup Request
E42 Setup Response
RIC Subscription Request (RAN_FUNC_ID 2)
RIC Subscription Response
RIC Indication carrying a KPM report (mark that it repeats periodically)

### Step 1: Draw the full MSC — 7 points

![Diagram with full MSC](images/diagram.png)<br>

*Figure: Diagram with full MSC*

The RIC Control Request was not observed in this lab.

### Step 2: Separate capability, data and control — 5 points

| Claim | True in this lab? | Your evidence |
|---|---|---|
| The gNB supports the KPM Service Model | Yes | `ric.log` line `28`: `Accepting RAN function ID 2 with def = ORAN-E2SM-KPM` |
| The RIC knows this gNB exists | Yes | `ric.log` line `27`: `E2 SETUP-REQUEST rx ... Node ID 3584 RAN type ngran_gNB` |
| An xApp receives KPM measurements from this gNB | Yes | `xapp-kpm.log` line `261`: `22 KPM ind_msg` |
| An xApp changed the gNB scheduler | No | No `RIC Control Request` appears in logs `xapp-kpm.log` line `26` shows a KPM subscription request|

### Step 3: The message that never appeared — 3 points

No `RIC Control Request` appeared in the logs. So there is no evidence that the xApp sent a RAN control action and tthe absence of a `RIC Control Request` is legit evidence because this lab uses a KPM monitoring xAppp. Its observed role is to connect to measurements and receive periodic KPM Indications.















