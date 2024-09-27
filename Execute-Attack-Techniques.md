Executing attack techniques in Halberd is easy and require a few simple steps on the GUI.

1. Open `Attack` view
2. Select a `target environment` from Attack Tabs
> Example :  EntraID
3. Select a `tactic` from Tactics Dropdown
> Example : Initial Access
4. Select a `technique` from Technique Options
> Example : Establish Access via Device Code Flow
5. Configure the technique with your inputs
> Example: 
```
Tenant ID : aa6e5951-e55d-54cb-113h-010a9999aal7

Client ID : [keep default]

Scope : [keep default]
```
6. Press `Execute Technique` button
> When the technique is running, the `Response` view will display a loading animation
7. `Review results` and follow instructions in `Response` window
> To save output of execution for later analysis, hit the `Download` button
8. Executed techniques are recorded in Halberd logs and can be viewed later in `Trace` view

> Note: As expected, _Initial Access_ techniques do not require an active session. However, for any other technique, please ensure you have the required access available and set in the `Access` view.

## Configuring Techniques
To configure an attack technique - 
1. Provide inputs for all required field in the technique configuration. Required fields are indicated by * next to field name.
2. All optional fields (without *) have a default value configured for them. The default value is displayed inside the input field.
3. The default value can be changed by entering a new input if needed. 

## Sample Screenshot

![Example of Executing Technique in Halberd](https://github.com/openrec0n/Halberd-Media-Assets/blob/main/Media/uc_abusing_hidden_roles/executing_technique_example.png)