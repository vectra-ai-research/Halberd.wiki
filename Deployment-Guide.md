
Deploying Halberd is super easy (but hey its ok if its a star-crossed day 🤷🏻‍♂️). 

Halberd is supported on [Linux](https://github.com/vectra-ai-research/Halberd/wiki/Deployment-Guide/#linux--macos-deployment), [macOS](https://github.com/vectra-ai-research/Halberd/wiki/Deployment-Guide/#linux--macos-deployment) & [Windows](https://github.com/vectra-ai-research/Halberd/wiki/Deployment-Guide/#windows-deployment). Checkout the deployment guide for each platform and make sure to review the pre-requisites first.

## Prerequisites
* Python3
  * [Linux](https://www.python.org/downloads/source/)
  * [macOS](https://www.python.org/downloads/macos/)
  * [Windows](https://www.python.org/downloads/windows/)
* [pip](https://pip.pypa.io/en/stable/getting-started/)
* [Git](https://git-scm.com/downloads) - Optional
  * To get Halberd without Git, download it directly from [GitHub here](https://github.com/vectra-ai-research/Halberd/archive/refs/heads/main.zip)

## Windows Deployment

### 1. Download or Clone from GitHub
`$ git clone https://github.com/vectra-ai-research/Halberd.git`

### 2. Move to Halberd Directory
`$ cd Halberd`

### 3. Create & Activate Python Virtual Environment
`$ python3 -m venv venv`

`$ .\venv\Scripts\activate`

### 4. Install dependencies
`$ pip install -r requirements.txt`

### 5. Install Azure CLI
1. Download the MSI installer from [Microsoft's official download page](https://aka.ms/installazurecliwindowsx64).

1. Run the installer and follow the on-screen prompts.

1. Restart any open command prompts.
* See detailed instructions [here](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-windows?tabs=azure-cli)

### 6. Start Halberd
`$ python Halberd.py`

## macOS Deployment

### 1. Download or Clone from GitHub
`$ git clone https://github.com/vectra-ai-research/Halberd.git`

### 2. Move to Halberd Directory
`$ cd Halberd`

### 3. Create & Activate Python Virtual Environment
`$ python3 -m venv venv`

`$ source venv/bin/activate`

### 4. Install dependencies
`$ pip install -r requirements.txt`

### 5. Install Azure CLI
`$ brew update && brew install azure-cli`
* See detailed instructions [here](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-macos)

### 6. Start Halberd
`$ python3 Halberd.py`

## Linux Deployment

### 1. Download or Clone from GitHub
`$ git clone https://github.com/vectra-ai-research/Halberd.git`

### 2. Move to Halberd Directory
`$ cd Halberd`

### 3. Create & Activate Python Virtual Environment
`$ python3 -m venv venv`

`$ source venv/bin/activate`

### 4. Install dependencies
`$ pip install -r requirements.txt`

### 5. Install Azure CLI
`$ curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash`
* See distribution specific instructions [here](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-linux?pivots=apt)

### 6. Start Halberd
`$ python3 Halberd.py`
