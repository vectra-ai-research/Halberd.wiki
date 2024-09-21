# Establish Access
1. Navigate to `Attack` page
2. Select target environment from tabs [EntraID, M365, Azure, AWS]
3. Select `Initial Access` from the tactics dropdown
4. Select an initial access technique
5. Fill out required configuration details
6. Execute technique
7. If technique is successful, navigate back to `Access` page and review your access information

## EntraID/M365 Access
EntraID and M365 access in Halberd is managed using [Microsoft Graph access tokens](https://learn.microsoft.com/en-us/graph/auth/auth-concepts).

Multiple access tokens can be stored in Halberd and used interchangeably across different EntraID / M365 techniques. 

### Select / Switch Access Token
1. Navigate to `Entra ID / M365 - Access Info` section on `Access` page
2. Select a available token from the `Set Access` dropdown
> If the dropdown is empty, it indicates you have not established access and have no available tokens. 
3. Step 2 sets the token as the active EntraID/M365 token in Halberd. Any technique executed will use this access token to make subsequent graph requests.

Note : You can switch tokens between technique executions, enabling executing one technique from one access and another technique from different access. 

### View Access Details
1. Select a token from `Set Access` dropdown
2. This will generate the token information in the details window to the right
2. Review token information to understand the associated access and permissions of the selected token

### Remove Access
Tokens can be deleted from the app if you no longer need them. 
1. Select a token from `Set Access` dropdown
2. Review details in the details window to ensure its the correct token
3. Click on `Remove Access` button. This will delete the token permanently from Halberd
4. Refresh the page to view changes

## AWS Access
AWS access is created and managed using [boto3](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/session.html) sessions

### Select / Switch Session
1. Navigate to `AWS - Access Info` section on `Access` page
2. Select a available session from the `Set Access` dropdown
> If the dropdown is empty, it indicates you have not established access and have no available sessions. 
3. Step 2 sets the session as the active AWS session in Halberd. Any technique executed will use this session to make subsequent requests.

Note : You can switch sessions between technique executions, enabling executing one technique from one session and another technique using different session. 

### View Session Details

### Remove Session


## Azure Access

### Select / Switch Access

### View Access Details

### Remove Access