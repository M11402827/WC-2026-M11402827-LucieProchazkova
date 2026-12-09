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

   Yes, it does, because the xApp is `nb_id = 3584`, which matches the RIC Node ID `3584` and the gNB ID `0xe00` and the same gNB identity therefore appears in these three places: `gNB_ID = 0xe00`, `Node ID = 3584` , `nb_id = 3584`.

2. The xApp connects to the RIC, not directly to the gNB. Why? Name the interface at each end.

   Because the xApp connects to the Near-RT-RIC, because the RIC acts as the intermediary between xApps aand E2 nodes. The xApp communicates with the RIC through the E42 interface and the gNB communicates with the RIC through the E2 interface.








