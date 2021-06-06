+ A batch job essentially follows the following schema:

[[images/10. Spinning_up_a_Batch_Job/schema.png]]

  We submit a number of copies of a job to AWS Batch and it spins up containers for every job and runs the job inside the containers. We have scripted it such that all the resulting *.silent files are push to a folder that you specify in your S3 bucket.


+ Before starting the job ensure that AWS CLI is configured. You can check by entering `aws configure` and ensuring that the required fields are filled.
+ We will be submitting jobs to AWS Batch using the **job_submission.sh** script. It has five required arguments:
  
  + Job_name
  + Job Queue Name - Name of the job queue you created in step 9.
  + Job Definition Name - Name of the job definition you created in step 9.
  + Number of Iterations - Any non-negative number between 1 and 1,000,000.
  + S3 Bucket Name

  An example job submission would be `./job_submission.sh Alanine_Job Bqueue Bjobdef 7200 rosetta-storage`.
  This would create 7200 jobs labelled 1 through 7200 in the **Bqueue** job queue using **Bjobdef** job definition. All the silent files generated would be periodically sent to **Alanine_Job** folder in the **rosetta-storage** S3 bucket. You don't need to create the **Alanine_Job** folder in S3; the script will automatically do it for you. 

# Sample Batch Job #

+ Create a compute environment with only C4.large with the following JSON in a file named **compenv.json**:
  

  `{
  "computeEnvironmentName": "Batch_Comp_Env",
  "type": "MANAGED",
  "state": "ENABLED",
  "computeResources": {
    "minvCpus": 0,
    "maxvCpus": 2,
    "desiredvCpus": 0,
    "instanceTypes": [
      "c4.large"
    ],
    "type": "SPOT",
    "bidPercentage": 45,
    "spotIamFleetRole": "arn:aws:iam::XXXXXXXXXXXXX:role/aws-ec2-spot-fleet-role",
    "subnets": [
      "subnet-8481XXXX",
      "subnet-51d4XXXX", 
      "subnet-3decXXXX",
      "subnet-5184XXXX",
      "subnet-9037XXXX"
    ],
    "securityGroupIds": [
      "sg-a900XXXX"
    ],
    "ec2KeyPair": "batch-rosetta",
    "instanceRole": "arn:aws:iam::XXXXXXXXXXXXX:role/ecsInstanceRole"
  },
"serviceRole": "arn:aws:iam::XXXXXXXXXXXXX:role/service-role/AWSBatchServiceRole"
}`

  with the following command : `aws batch create-compute-environment --cli-input-json file://~/compenv.json`


+ Next create a job queue named **BatchQueue** with the following JSON stored in a file named **queue.json** :

  `{
  "jobQueueName": "BatchQueue",
  "state": "ENABLED",
  "priority": 1,
  "computeEnvironmentOrder": [
    {
      "order": 1,
      "computeEnvironment": "Batch_Comp_Env"
    }
  ]
}`

with the command `aws batch create-job-queue --cli-input-json file://~/queue.json`.


+ Next register a job definition named **BatchJobDef** using the following JSON stored in a file named **jobdef.json** : 

  `{
  "image": "XXXXXXXXXXX.dkr.ecr.us-east-1.amazonaws.com/rosetta-batch:batchsemifinal",
  "vcpus": 1,
  "memory": 750,
  "user": "root"
}`

with the command `aws batch register-job-definition --job-definition-name BatchJobDef --type container --container-properties file://~/jobdef.json`

+ We then submit 10 jobs with the command `./job_submission.sh Alanine_Job BatchQueue BatchJobDef 10 rosetta-storage` where **Alanine_Job** is the job name, **BatchQueue** is the name of the job queue, **BatchJobDef** is the name of the job definition **without** any revision tags, 10 is the number of iterations required, and **rosetta-storage** is the name of our S3 bucket. 

+ A file named **Alanine_Job_job_id_list.txt** is generated that has a list of jobs that were submitted along with their respective job IDs.

+ To terminate a job, say Alanine_Job_3, we use the **terminate_job.sh** file like so:
  `./terminate_job.sh Alanine_Job 3 3`.

+ To terminate a range of jobs say from 4 till 7, we use **terminate_job.sh** like so:
  `./terminate_job.sh Alanine_Job 4 7`