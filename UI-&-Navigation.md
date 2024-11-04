Halberd web app is intuitive and easy to navigate around (for most part 🙄). This document highlights different views / pages in the app. 

# Halberd Home (/)
The home page is a landing page when you first access Halberd. It provides information about the app, matrix of available techniques and other information regarding the testing coverage. `Home` can be accessed by clicking on the Halberd logo from anywhere in the app.

# Attack (/attack)
The Attack view hosts all the attack technique modules to run testing against a target environment. Various sections of the attack page are described below -

### Attack Tabs
The Attack view has tabs for each attack surface (Entra ID / M365 / Azure / AWS) available in Halberd. Users can freely switch between running techniques against different attack surfaces. 

### Access Button
The access button is a dynamic button that indicates whether a valid access is available to the target tenant (Red - No access / Green - Valid Access). Clicking on the button opens a modal to reveal detailed information about the access and allows users to manage access.  

### Tactics Drop Down
The dropdown lists tactics available specifically for each attack surface. Tactics follow [MITRE ATT&CK](https://attack.mitre.org/matrices/enterprise/cloud/) framework wherever applicable. Techniques not listed in ATT&CK are categorize into tactics that make the most logical sense. 

### Technique Options
Halberd Techniques are auto populated based on the attack surface and tactics selected by the user. Techniques are executable modules that can be used to test an environment. Selecting a technique displays the config required to execute the technique. 

### Technique Configurator
Each technique has its own specific configurations. Halberd web app provides an easy way to configure techniques by asking users to input the least required parameters. 

* Required fields are indicated with an * 
* Optional fields have a default value configured which are displayed in the input field. Users can click on the optional field and change the value. 

> Note : There maybe techniques that do not require any inputs from user apart from an active session (think most recon techniques).

### Technique Actions
There are 3 main actions on a technique - 
* Execute Technique - Press the `Execute Technique` button to execute the technique with the inputs configured. 

* About Technique - Press the `About Technique` button to learn more about the selected technique. 

* Add to Playbook - Press the `Add to Playbook` button to add the technique along with the configured inputs as a step in a Halberd playbook.  

### Response  
The Response section displays the output of an executed technique. This includes the response from a successful execution and any associated error messages. Outputs for most techniques are formatted and parsed automatically for easy understanding.

The download button lets users download the entire raw response from the technique execution for offline analysis. 

# Recon (/recon)
The Recon view hosts numerous reconnaissance dashboards that allow for fast and easy recon activity. This includes interactive graphs to data dashboards. Users can target an identity, role or any other resource to recon in the target environment. Halberd will execute a collection of automated recons in the background to gather useful information related to the resource. 

Note: New `RECON` dashboards are constantly added and existing ones are updated to provide useful information and enable different use cases. 

# Automator (/automator)

Automator allows managing & executing attack playbooks for easier and faster security testing. Automator visualizes playbooks and provides options to execute or schedule the playbook.

> Playbooks are a sequence of attack techniques that can emulate an attacker behavior, a known incident or a testing plan.  

Users can **view**, **edit**, **create**, **delete**, **import** and **export** Halberd playbooks.

# Analyse (/attack-analyse)
Analyse page shows an intuitive analysis dashboard that processes all attack executions and provides valuable insights into the performed testing. 

# Attack History
Attack History allows users to view execution logs and outputs of all technique executions. 

## [Deprecated]
# Access (/access)
> Note: This is only available on older versions. In newer version access management is part of Attack

This page is the Halberd Access Manager that allows to view and manage access to various targets for testing. 
Users can view, set, and delete access to each target environment.

# Trace (/attack-trace)
> Note: This is only available on older versions. In newer version access management is part of Attack

Trace view offers reporting and tracking of Halberd's activity. Halberd logs attack techniques executed along with the technique information. 

Users can **view** and **download** the logs directly from the Trace view. 

Click on `Download Report` to download a HTML report of analysis of all the activities executed using Halberd. 