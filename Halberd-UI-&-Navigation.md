# Halberd UI
Halberd web app is intuitive and easy to navigate around (for most part 🙄). This document highlights different views / pages in the app. 

## Halberd Home
The home page is a landing page when you first access Halberd. It provides information about the app, matrix of available techniques and other information regarding the testing coverage. `Home` can be accessed by clicking on the Halberd logo from anywhere in the app.

## Access
This is the Halberd Access manager that allows users to view and manage access to various targets for testing. Users can view active tokens / sessions, their validity and associated privileges and also switch between them to execute different kinds of actions. 

## Attack
The Attack view hosts all the execution modules to launch different techniques against a target environment. 

#### Attack Tabs
The Attack view has tabs for each attack surface (Entra ID, M365, Azure, AWS) available in Halberd. Users can freely switch between running techniques from different attack surfaces. 

#### Tactics Drop Down
The dropdown under each tab lists tactics available for each attack surface. Tactics follow [MITRE ATT&CK](https://attack.mitre.org/matrices/enterprise/cloud/) framework wherever applicable. For techniques not listed in ATT&CK, we categorize them into tactics that make the most logical sense. 

#### Techniques
Halberd Techniques are auto populated based on the attack surface and tactics selected by the user. Techniques are executable modules that can be used to test against an environment. Selecting a technique displays the config for the technique required to execute it. To execute a technique users can input the required config and hit `Execute Technique` button. To learn more about a technique users can click on `About Technique` button which brings up the information pane.  

Note: Some techniques may not require any input from the user apart from an active access session.

#### Response  
The Response view displays the output of an executed technique. This includes the response from a successful execution and any associated errors. Outputs for most techniques are formatted and parsed for easy understanding of user. Each technique is written to handle its response based on what's important for the specific technique. Halberd parses and displays the response accordingly. 

## Recon
The Recon view hosts numerous reconnaissance dashboards that allow for fast and easy recon activity. This includes interactive graphs to data dashboards. Users can target an identity, role or any other resource to recon in the target environment. Halberd will execute a collection of automated recons in the background to gather useful information related to the resource. 

Note: New `RECON` dashboards are constantly added and existing ones are updated to provide richer information. 

## Trace

Trace view offers reporting and tracking of Halberd's activity. Halberd logs attack techniques executed along with the technique information. 

Users can **view** and **download** the trace report directly from the Trace view. The report is in HTML format.

From the top navigation bar, navigate to `Trace`. 

Click on `Download Trace` to download a local copy of the activity trace. 

## Automator

Automator allows managing & executing attack testing playbooks. Automator visualizes playbooks and provides options to execute or schedule the playbook.

- Playbooks are a sequence of attack techniques that emulate an attacker behavior, a known incident or a testing plan.  

Users can **view**, **edit**, **create**, **delete**, **import** and **export** Halberd playbooks.