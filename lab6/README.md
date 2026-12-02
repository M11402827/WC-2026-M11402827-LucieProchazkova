# Wireless Communications Lab6
###### tags: `Wireless Communications`

## :notebook_with_decorative_cover: Lab 6: NTN Initial Access and RRC Connection Setup

## 1. Lab Goal

In this lab, you will use the OAI RFsimulator to create a transparent LEO satellite channel and observe how a UE performs synchronization, reads system information, completes Random Access, and establishes an RRC connection in an NTN environment with long propagation delay and Doppler shift.

This lab ends when RRCSetupComplete and RRC_CONNECTED are observed. Later procedures such as NAS Registration, PDU Session establishment, and user-plane traffic are outside the scope of this lab.

The main procedure is:

Load the LEO satellite channel model
- Cell search / initial synchronization
- MIB / SIB1 / SIB19
- Msg1 PRACH
- Msg2 RAR
- Msg3 RRCSetupRequest
- Msg4 RRCSetup
- RRCSetupComplete
- RRC_CONNECTED

## 2. Files Produced in This Lab

You will start the gNB, T-tracer recorder, and NR UE and produce the following files from the same experiment run:

- Lab6-NTN-ue.log
- Lab6-NTN-gnb.log
- Lab6-NTN-macnr.pcap

Complete the data collection and confirm that RRC Setup succeeded before analyzing your log and PCAP files.

## 3. Prerequisites

Before starting the lab, confirm that:

- The OAI gNB and NR UE have been built.
- All commands below are executed from the openairinterface5g root directory.

This lab does not analyze Core procedures. The Core is started only to allow the normal SA UE procedure to run reliably.

## 4. Start the NTN System and Collect Data

### 4.1 Create the output directory

![Cell search](images/cell_search.png)<br>

*Figure: Cell search*