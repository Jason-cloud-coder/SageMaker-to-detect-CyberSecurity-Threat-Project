# Project backgroud

Cybersecurity Threat Detection System using Amazon SageMaker. 
The system identifies anomalous network activity that may indicate cyberattacks, such as DDoS attacks, unauthorized access, or phishing attempts. 
The machine learning pipeline automates data ingestion, preprocessing, model training, deployment, and inference.


### Diagram
the architectural diagram for the project:

![alt text](image.png)



### AWS services related

- Amazon SageMaker: Trains, deploys, and serves the machine learning model. [Machine Learning]
- Amazon S3: Stores raw network traffic logs, preprocessed data, and model artifacts. [Storage]
- AWS Lambda: Automates data preprocessing tasks and feature extraction. [Compute]
- Amazon CloudWatch: Monitors model performance and logs security threats. [Monitoring]
- AWS IAM: Manages permissions and security policies for accessing AWS services. [Security]


### Steps

1. Preprocess Data and Feature Engineering
2. Training and Testing a Model using XGBoost
3. Deploy and Serve the Model
4. Automating with SageMaker Pipelines


# Setp1 Preprocess Data and Feature Engineering

In this step, you’ll prepare network traffic data to train a machine learning model for cybersecurity threat detection. You’ll set up your AWS environment, fetch a public dataset, clean the data, engineer meaningful features, and save the processed data for training.

### Create an IAM Role for SageMaker
SageMaker needs permissions to access other AWS services (like S3). We use IAM roles to grant these permissions securely.

![alt text](image-1.png)

Add S3 Permissions (After Creation)
- Search and attach *AmazonS3FullAccess*

### Set Up Amazon SageMaker Notebook Instance

Create notebook instance
![alt text](image-2.png)

### Download & Upload a Public Dataset to S3
- Dataset: UNSW-NB15
- Download: UNSW_NB15_training-set.csv 
- Upload to S3:

![alt text](image-3.png)

### Load & Explore the Dataset in SageMaker

run python codes to load the dataset:

![alt text](image-4.png)

### Clean, Feature Engineer, Encode, and Normalize Data

1. Drop irrelevant columns
- id is just a row number and has no predictive value.
- attack_cat is a more detailed attack type label, but for binary classification (label = malicious or normal), it’s not needed.

2. Feature engineering (before encoding & scaling)
We create new features from existing ones to help the model detect patterns:
byte_ratio – Source bytes / (Destination bytes + 1)
- Helps detect traffic that’s heavily one-sided.
- +1 prevents division by zero.
is_common_port – 1 if destination port is 80, 443, or 22
- Flags traffic over common HTTP/HTTPS/SSH ports.
flow_intensity – (Source packets + Destination packets) / (Duration + 1e-6)
- Measures packet rate; useful for spotting floods or spikes.
- Small number (1e-6) prevents division by zero.

3. One-hot encode categorical features
- Converts text columns like proto, service, and state into multiple binary columns.
- Each unique category becomes its own column with 1 (present) or 0 (absent).

4. Convert booleans to integers
- Some one-hot columns might be True/False.
- We explicitly convert them to 1/0 for compatibility with ML models.

5. Scale numerical features
- Standardize all numeric columns except label so they have mean 0 and standard deviation 1.
- Prevents features with larger ranges (e.g., byte counts) from dominating smaller-range features (e.g., ratios).

![alt text](image-5.png)

### Save the Preprocessed Data to S3

![alt text](image-6.png)

![alt text](image-7.png)


# Step2 Training and Testing a Model using XGBoost

### Load Preprocessed Data from S3
![alt text](image-9.png)

### Split Data into Train/Test Sets
![alt text](image-12.png)

### Upload Training and Test Data to S3
![alt text](image-10.png)
![alt text](image-11.png)

### Set Up the XGBoost Training Job

![alt text](image-13.png)

![alt text](image-14.png)

### Evaluate Model Performance

![](image-15.png)

![alt text](image-16.png)


# Step3 Deploy and Serve the Model

### Create a SageMaker Model from the Trained Model Artifact
![alt text](image-17.png)

### Deploy the Model as a SageMaker Endpoint
![alt text](image-18.png)

### Test the Deployed Endpoint
![alt text](image-19.png)

# Step4 Automating with SageMaker Pipelines

### Define the SageMaker Pipeline Workflow
We define a pipeline that includes data preprocessing, training, evaluation, and deployment.

```vim
# SageMaker Pipeline
import boto3
import sagemaker
from sagemaker.workflow.pipeline import Pipeline
from sagemaker.workflow.steps import TrainingStep
from sagemaker.workflow.parameters import ParameterString
from sagemaker.inputs import TrainingInput
from sagemaker import image_uris

# Setup
session = sagemaker.Session()
role = sagemaker.get_execution_role()
bucket = 'cybersecurity-ml-data1'

# Parameters
training_instance_type = ParameterString(
    name="TrainingInstanceType", 
    default_value="ml.m5.large"
)

# Use built-in XGBoost (same as your step 3.3)
xgb_estimator = sagemaker.estimator.Estimator(
    image_uri=image_uris.retrieve("xgboost", session.boto_region_name, version="1.3-1"),
    role=role,
    instance_count=1,
    instance_type=training_instance_type,
    output_path=f's3://{bucket}/pipeline-model-output/',
    hyperparameters={
        'objective': 'binary:logistic',
        'num_round': 100,
        'max_depth': 5,
        'eta': 0.2,
        'gamma': 4,
        'min_child_weight': 6,
        'subsample': 0.8,
        'verbosity': 1
    }
)

# Training Step
step_train = TrainingStep(
    name="TrainCybersecurityModel",
    estimator=xgb_estimator,
    inputs={
        "train": TrainingInput(
            s3_data=f's3://{bucket}/xgboost-data/train/train.libsvm',
            content_type="text/libsvm"
        ),
        "validation": TrainingInput(
            s3_data=f's3://{bucket}/xgboost-data/test/test.libsvm',
            content_type="text/libsvm"
        )
    }
)

# Create Pipeline
pipeline = Pipeline(
    name="simple-cybersecurity-pipeline",
    parameters=[training_instance_type],
    steps=[step_train],
    sagemaker_session=session,
)

# Run Pipeline
def run_pipeline():
    pipeline.upsert(role_arn=role)
    print("Pipeline created successfully!")
    
    execution = pipeline.start()
    print(f"Pipeline execution started: {execution.arn}")
    return execution

print("Automated pipeline ready! Run: execution = run_pipeline()")
```

![alt text](image-20.png)

### Trigger the Pipeline Execution
Once the pipeline is defined, we trigger execution to run the entire workflow:

![alt text](image-21.png)

### Automate Retraining with AWS EventBridge

Create Lambda Function First
- Function name: `XXXX`
- Runtime: Python 3.9

Lambda code:
```vim
import json
import boto3

def lambda_handler(event, context):
# Initialize SageMaker client
    sagemaker_client = boto3.client("sagemaker")

    try:
# Start your pipeline
        response = sagemaker_client.start_pipeline_execution(
            PipelineName="XXXXXXX"# Your pipeline name
        )

        print(f"Pipeline started: {response['PipelineExecutionArn']}")

        return {
            "statusCode": 200,
            "body": json.dumps({
                "message": "Pipeline execution started successfully",
                "executionArn": response['PipelineExecutionArn']
            })
        }

    except Exception as e:
        print(f"Error: {str(e)}")
        return {
            "statusCode": 500,
            "body": json.dumps(f"Error starting pipeline: {str(e)}")
        }
```

### Add SageMaker permissions to Lambda
![alt text](image-22.png)

### Create EventBridge Rule

Go to AWS EventBridge Console → Rules → Create rule
- Name: `xxxxxxx`
- Event bus: default
- Rule type: Rule with an event pattern → Custom pattern

![alt text](image-23.png)

![](image-24.png)

![alt text](image-25.png)

### Test the Automation

Enable S3 Event Notifications
Go to your S3 bucket → Properties → Event notifications
- Create event notification
- Name: `new-data-notification`
- Prefix: `new-data/`

![alt text](image-26.png)

![](image-27.png)


### What This Automation Does:

1. New Data Arrives → File uploaded to s3://cybersecurity-ml-data1/new-data/
2. S3 Notifies EventBridge → S3 sends event to EventBridge
3. EventBridge Triggers Lambda → Lambda function receives the event
4. Lambda Starts Pipeline → Your SageMaker pipeline begins training
5. Automatic Retraining → Model updates without manual intervention
   
![alt text](image-28.png)

![alt text](image-30.png)

![alt text](image-31.png)

# Conclusion

This project successfully demonstrates how to build and deploy a machine learning-based cybersecurity threat detection system using Amazon SageMaker and other AWS services. By integrating *Amazon S3*, *Amazon SageMaker*, *AWS Lambda*, *Amazon CloudWatch*, and *SageMaker Pipelines*, we created a robust, scalable, and automated ML pipeline capable of detecting malicious network activity in near real-time.

This hands-on project provides valuable experience building production-grade ML solutions in the cloud. It also sets the stage for integrating advanced capabilities like real-time alerting, continuous training, and threat visualization dashboards.