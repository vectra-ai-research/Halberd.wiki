
Deploying Halberd is super easy (but hey its ok if its a star-crossed day 🤷🏻‍♂️). 

## Prerequisites
* Python3
  * [Linux](https://www.python.org/downloads/source/)
  * [macOS](https://www.python.org/downloads/macos/)
  * [Windows](https://www.python.org/downloads/windows/)
* [pip](https://pip.pypa.io/en/stable/getting-started/)
* [Git](https://git-scm.com/downloads) (optional)
  * To get Halberd without Git, download it directly from [GitHub here](https://github.com/vectra-ai-research/Halberd/archive/refs/heads/main.zip)

Halberd can be installed in few minutes. Halberd is supported on [Linux](https://github.com/vectra-ai-research/Halberd/wiki/Deployment-Guide/#linux--macos-deployment), [macOS](https://github.com/vectra-ai-research/Halberd/wiki/Deployment-Guide/#linux--macos-deployment) & [Windows](https://github.com/vectra-ai-research/Halberd/wiki/Deployment-Guide/#windows-deployment). Checkout the deployment guide for each platform. 

## Linux / macOS Deployment

### 1. Download or Clone from GitHub
`$ git clone https://github.com/vectra-ai-research/Halberd.git`

### 2. Move to Halberd Directory
`$ cd Halberd`

### 3. Create & Activate Python Virtual Environment
`$ python3 -m venv venv`

`$ source venv/bin/activate`

### 4. Install dependencies
`$ pip install -r requirements.txt`

### 5. Launch Halberd
`$ python3 Halberd.py`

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

### 5. Launch Halberd
`$ python Halberd.py`
