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

Every code block starts with cd ~/openairinterface5g and walks to the directory it needs. Copy each block whole and it will work; do not paste just one line of it.

Logs always go to lab7-artifacts/ in the OAI root. Because both working directories are three levels below the root, the log paths inside the blocks are all ../../../lab7-artifacts/.


![LEO channel model loaded](images/init_satelite.png)<br>

*Figure: LEO channel model loaded*

