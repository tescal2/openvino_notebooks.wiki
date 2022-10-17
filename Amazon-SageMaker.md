## Instructions to Run the Notebooks in Amazon SageMaker Studio
The steps below assume that you have an [AWS account](https://console.aws.amazon.com/console/home?nc2=h_ct&src=header-signin) and access to [Amazon SageMaker Studio](https://aws.amazon.com/sagemaker/studio/). The entire one-time setup process may take up to 15 minutes.

### Pre-requisite: Log into your Amazon SageMaker Studio Environment

![aws](https://user-images.githubusercontent.com/11755966/196302798-95f1054f-393f-44ec-82d7-2198a638c3dd.png)

*Note: The Amazon SageMaker free tier usage per month for the first 2 months is 250 hours of ml.t3.medium instance on Studio notebook. In this example, we are using an ml.t3.medium instance.*

Allow a couple minutes for your environment to spin up. You should see the following loading screen:
![aws2](https://user-images.githubusercontent.com/11755966/196302634-9f48bba3-502a-428b-9a9b-99ae5141f3e7.png)

Then, open a Terminal Session
![aws3](https://user-images.githubusercontent.com/11755966/196302654-33c84c6d-4ab8-4431-92a6-197bdb8cc41a.png)

### Step 1: From the terminal, create a Conda Environment
```bash
conda create --name openvino_env python=3.9
```

### Step 2: Activate the Environment
```bash
conda activate openvino_env
```

### Step 2b: Ensure packages are installed in the environment
```bash
conda install ipykernel
```

### Step 3: Clone OpenVINO Notebooks
```bash
git clone https://github.com/openvinotoolkit/openvino_notebooks.git
```

### Step 4: Change Directory to openvino_notebooks
```bash
cd openvino_notebooks
```

### Step 5: Upgrade pip
```bash
python -m pip install --upgrade pip
```

### Step 5b: Install Requirements
```bash
pip install -r requirements.txt
```

### Step 6: Add openvino_env to PATH
```bash
set PATH="/anaconda/envs/openvino_env/bin;%PATH%"
```

### Step 7: Run the Notebooks!
To run the notebooks, click on the top level *‘openvino_notebooks’* folder and navigate to your example:  <br>
![aws4](https://user-images.githubusercontent.com/11755966/196302697-1104f7e5-323f-4945-88ef-831519e3359c.png)

We chose the hello world notebook. 

*Note: Please also make sure you are using the *'openvino_env'* environment (not Python 3).*
![aws5](https://user-images.githubusercontent.com/11755966/196302714-19a12073-16ea-4b37-b24d-0d421787022c.png)

Next, run the cells: 
![aws6](https://user-images.githubusercontent.com/11755966/196302722-26747efb-2a90-416d-9253-c75ecc6d4ddb.png)

