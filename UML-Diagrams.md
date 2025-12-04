# 1.0 State Diagrams

## 1.1 Watch States
<img width="931" height="218" alt="SYSC4907StateDiagram" src="https://github.com/user-attachments/assets/36fbb5b0-6d00-40af-a2dd-0ee3948b6887" />


**Description:** These are the collection and display states of the watch. The watch goes from a main, no experiment mode, into STARTED when the user inputs a valid experiment ID. The data collection occurs during GAIT, as well as during during MEMORY_COLLECTING.

# 2.0 Sequence Diagrams

## 2.1 Joining An Experiment
<img width="614" height="471" alt="Capstone_Sequences-2 1 Joining-Experiment" src="https://github.com/user-attachments/assets/39a49211-93d5-49a6-830f-999afac7d035" />

**Description:** First, a clinician creates an experiment in the database for the patient. Then, the patient enters the experiment ID on the watch and is successfully registered to participate.

## 2.2 Checking Experiment Status
<img width="621" height="382" alt="Capstone_Sequences-2 2 Check-Status" src="https://github.com/user-attachments/assets/7d8a8740-8b85-4a78-a7f0-62c8ae2f1e66" />

**Description:** During the experiment, a thread sends pings every 1 second to the web app querying on the current experiment status, which is controlled by the clinician.

## 2.3 Starting Gate Analysis
<img width="685" height="481" alt="Capstone_Sequences-2 3 Gait Analysis" src="https://github.com/user-attachments/assets/1faec7ee-2a71-440c-bca5-40b71683d3a3" />

**Description:** Upon the user getting up to walk around with the smart watch, the clinician will begin gait analysis. As seen in sequence 2.2, the watch will observe the state change, and will begin collecting data as a result

## 2.4 Web Client and Watch Time Sync
<img width="643" height="771" alt="SYSC4907TimeSynching" src="https://github.com/user-attachments/assets/ed6b0291-afd5-4b96-912c-12643b1cffe7" />

**Description:** The web client and the watch use a handshake similar to PTP to establish a shared time delay despite differences in their internal clocks

## 2.5 Short Term Memory Test
<img width="700" height="601" alt="Screenshot 2025-11-13 at 5 33 27 PM" src="https://github.com/user-attachments/assets/f312b3b8-0b1d-4fc4-8343-c36b6daedb33" />

**Description:** This diagram outlines how customization settings are submitted, how memorization and comparison rounds are delivered, and how results are generated and returned to the user.

## 2.6 User Access
<img width="623" height="624" alt="User_Login_ReWatch drawio" src="https://github.com/user-attachments/assets/5f6e1c32-631f-42ca-bd1c-91759ce87f6e" />

**Description:** This diagram shows an overview of how users are able to access the web app and how the system handles the login and signup process.

# 3.0 Class Diagrams

# 4.0 Model Diagrams