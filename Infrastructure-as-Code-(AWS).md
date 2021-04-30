# Infrastructure as Code - AWS

[Terraform](https://www.terraform.io/) is used to create the underlying infrastructure to support Hydra.

## Remote State

When working collaboratively on a Terraform project, it is recommended to use remote state and lock files. Remote storage of the state and locks should be done before provisioning the infrastructure. Accomplishing this can be done using a S3 bucket and DynamoDB table to store the state and locks of a Terraform project respectively. To set up this remote backend, complete the following steps.

### Prerequesites
- Read and write access to S3 in AWS account

### Getting Started
1. Configure your [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html).
2. Change directory into `~/hydra/iac/aws/remote_state`.
3. Create variable definitions file (`.tfvars`) with suited values or manually enter variable values on command line.
4. Initialize the Terraform project.

   ```
   terraform init
   ```
5. Review and authorize changes to infrastructure.

   ```
   terraform apply
   ```

### Input Variables

| Name | Description | Type |
|------|-------------|------|
| remote\_state\_bucket\_name | The name of the bucket that stores the remote state of a Terraform project | `string` |
| remote\_locks\_dynamodb\_name | The name of the DynamoDB table that stores the remote locks of a Terraform project | `string` |
| remote\_locks\_read\_capacity | The read capacity of the DynamoDB table that stores the remote locks of a Terraform project | `number` |
| remote\_locks\_write\_capacity | The write capacity of the DynamoDB table that stores the remote locks of a Terraform project | `number` |

## Batch

[Batch](https://aws.amazon.com/batch/) is a cloud service that allows to run large-scale batch computing jobs using AWS. Batch relies on [compute environments](https://docs.aws.amazon.com/batch/latest/userguide/compute_environments.html), which contain [AWS ECS container instances](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ECS_instances.html) to run containerized batch jobs, and is able to dynamically scale in allocated CPUs based on different demands. These jobs are submitted to [job queues](https://docs.aws.amazon.com/batch/latest/userguide/job_queues.html) where they reside until they can be scheduled to run in a compute environment.

To support jobs being run using Batch in Hydra, this infrastructure setup supports tracking job metadata from Hydra using an [RDS](https://aws.amazon.com/rds/) MySQL instance whose credentials are stored in [Secrets Manager](https://aws.amazon.com/secrets-manager/). This database is initialized using a table setup SQL script that defines the schemas to be used within tables of the database, which is stored as a [S3](https://aws.amazon.com/s3/) bucket object. Once the database has been created, a [lambda function](https://aws.amazon.com/lambda/) is invoked using Terraform that will sequentially execute the data definition commands within the SQL script into the newly created database.

### Prerequisites
- Read and write access to all above mentioned services on your AWS account

### Getting Started

1. Configure your [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html).
2. Change directory into `~/hydra/iac/aws/batch`.
3. In `main.tf`, set the appropriate `bucket`, `region`, and `dynamodb_table` values to the remote backend that was created earlier. Set the `key` value to the path that the state and locks will be stored.
4. Create variable definitions file (`.tfvars`) with suited values or manually enter variable values on command line.
5. Initialize the Terraform project

   ```
   terraform init
   ```
6. **NOTE**: Step 7 and 8 can be completed together using `make build_lambda`.
7. Change directory into `~/hydra/iac/aws/batch/modules/lambda/function`. Execute the following command

   ```
   pip3 install pymysql sqlalchemy -t .
   ```
8. Next, select all folders and files in this directory and compress into a ZIP file named `batch_lambda.zip`.

   ```
   zip -r batch_lambda.zip .
   ```
9. Change directory into `~/hydra/iac/aws/batch`. Review and authorize changes to the infrastructure.

   ```
   terraform apply
   ```

### Modules

#### permissions

The `permissions` module is responsible for creating IAM roles with appropriate permissions to attach to the computer environment service, computer environment instance, and the lambda function.

Input Variables

| Name | Description | Type |
|------|-------------|------|
| compute\_envionment\_service\_role\_name | IAM name of the compute environment service role | `string` |
| compute\_envionment\_service\_iam\_policy\_arn | IAM policies attached to compute environment service role | `list(string)` |
| compute\_envionment\_instance\_role\_name | IAM name of the compute environment instance role | `string` |
| compute\_envionment\_instance\_iam\_policy\_arn | IAM policies attached to compute environment instance role | `list(string)` |
| lambda\_service\_role\_name | IAM name of the lambda function service role | `string` |
| lambda\_service\_iam\_policy\_arn | IAM policies attached to the lambda function service role | `list(string)` |


Output Variables

| Name | Description |
|------|-------------|
| compute\_environment\_service\_role\_arn | ARN of IAM role of the compute environment service role |
| compute\_environmnet\_instance\_profile\_arn | ARN of the IAM compute environment instance profile |
| lambda\_service\_role\_arn | ARN of the IAM lambda function service role |

#### secrets

The `secrets` module is responsible for randomly generating a username and password and then storing them in Secrets Manager.

Input Variables

| Name | Description | Type |
|------|-------------|------|
| username\_length | Number of characters in randomly generated username | `number` |
| password\_length | Number of characters in randomly generated password | `number` |
| username\_recovery\_window | Number of days before username secret can be deleted | `number` |
| password\_recovery\_window | Number of days before password secret can be deleted | `number` |
| username\_secret\_name | Name of the username secret | `string` |
| password\_secret\_name | Name of the password secret | `string` |

Output Values

| Name | Description |
|------|-------------|
| username | Randomly generated username |
| username\_secret | Secret name of the username of the RDS instance |
| password | Randomly generated password |
| password\_secret | Secret name of the password of the RDS instance |

#### networking

The `networking` module is responsible for creating a database subnet group to be associated with an RDS instance.

Input Variables

| Name | Description | Type |
|------|-------------|------|
| rds\_subnet\_group\_name | Name of the database subnet group to be created | `string` |
| rds\_subnets | The IDs of the subnets attached to be attached to the RDS subnet group | `list(string)` |

Output Values

| Name | Description |
|------|-------------|
| db\_subnet\_group | Name of the created database subnet group |

#### storage

The `storage` module is responsible for creating an RDS MySQL instance and storing the table setup SQL script as an S3 object.

Input Variables

| Name | Description | Type |
|------|-------------|------|
| table\_setup\_script\_bucket\_name | The name of the S3 bucket that will store the table setup script | string |
| table\_setup\_script\_bucket\_key | The key of the S3 bucket that will store the table setup script | string |
| table\_setup\_script\_local\_path | The local path of the SQL script to be executed in RDS | string |
| batch\_backend\_store\_identifier | The identifier of the RDS database to be created | `string` |
| allocated\_storage | The allocated storage of the RDS database to be created | `string` |
| storage\_type | The storage type of the RDS database to be created (in GiB) | `string` |
| db\_engine\_version | The engine version of the RDS MySQL database | `string` |
| db\_instance\_class | The instance class of the RDS database to be created | `string` |
| db\_default\_name | The name of the default database that is created in RDS | `string` |
| skip\_final\_snapshot | Whether a final snapshot is created immediately before the database is deleted | `bool` |
| db\_username | The admin username of the database | `string` |
| db\_password | The admin password of the database | `string` |
| db\_subnet\_group\_name | The name of the database subnet group | `string` |
| vpc\_security\_groups | The security groups associated with the database instance | `list(string)` |
| publicly\_accessible | Whether the RDS instance is made is made publicly accessible | `bool` |

Output Values

| Name | Description |
|------|-------------|
| db\_host | The hostname of the created RDS MySQL instance |
| table\_setup\_script\_bucket\_name | S3 Bucket that stores the table setup SQL script |
| table\_setup\_script\_bucket\_key | S3 Key of bucket that stores the table setup SQL script |

#### batch

The `batch` module is responsible for dynamically creating job queues and compute environments in AWS Batch.

Input Variables

| Name | Description | Type |
|------|-------------|------|
| aws\_region | AWS Region | string |
| compute\_environments | List of maps of compute environments to be created; map key name is 'name', map value name is 'instance_type' | list |
| compute\_environment\_instance\_profile\_arn | ARN of the instance profile to be used in compute environment | string |
| compute\_environment\_resource\_type | Resource type to be used in compute environment: Valid options are 'EC2' or 'SPOT' | string |
| compute\_environment\_max\_vcpus | Maximum vCPUs that the compute environment should maintain | number |
| compute\_environment\_min\_vcpus | Minimum vCPUs that the compute environment should maintain | number |
| compute\_environment\_security\_group\_ids | EC2 security groups associated with instances within compute environment | list(string) |
| compute\_environment\_service\_role\_arn | ARN of the IAM role allowing Batch to call other services | string |
| compute\_environment\_subnets | Subnets that compute resources are launched in | list(string) |
| compute\_environment\_type | The type of the compute environment: Valid options are 'MANAGED' or 'UNMANAGED' | string |
| job\_queues | List of maps of compute environments to be created; map key name is 'name', map value name is 'compute_environment' | list |
| job\_queue\_priority | Priority of the job queue | number |
| job\_queue\_state | The state of the job queue: Valid options are 'ENABLED' or 'DISABLED' | string |

#### lambda

The `lambda` module is responsible for building a lambda function with handler `batch_lambda.initialize_db`, and invoking this function.

Input Variables

| Name | Description | Type |
|------|-------------|------|
| aws\_region | AWS region | string |
| lambda\_service\_role\_arn | ARN of the IAM lambda function service role | string |
| lambda\_function\_file\_path | File path of the lambda ZIP file that will be executed | string |
| lambda\_function\_timeout | Timeout of the executed lambda function | number |
| lambda\_function\_name | Name of the lambda function that will be created | string |
| lambda\_security\_group\_ids | List of security groups to attach lambda function to | list(string) |
| lambda\_subnets | List of subnets to attach lambda function to | list(string) |
| database\_hostname | Hostname of the Batch RDS instance | string |
| database\_username\_secret | Secret name of the Batch RDS Username | string |
| database\_password\_secret | Secret name of the Batch RDS Password | string |
| database\_default\_name | Default database name created in RDS instance | string |
| table\_setup\_script\_bucket\_name | The name of the S3 bucket that will store the table setup script | string |
| table\_setup\_script\_bucket\_key | The key of the S3 bucket that will store the table setup script | string |

Output Variables

| Name | Description |
|------|-------------|
| lambda\_invocation\_response | Output of the invoked lambda function initializing the batch database |

### Useful Commands
`
make destroy
`

To destroy all of the Batch associated infrastructure in Hydra created with Terraform, there is a 3-step process involved:

1. Destroy all the job queues managed by this Terraform project.
   ```
   terraform destroy -target=module.batch.aws_batch_job_queue.batch_job_queue
   ```
2. Destroy all of the compute environments managed by this Terraform project.

   ```
   terraform destroy -target=module.batch.aws_batch_compute_environment.batch_compute_environment
   ```
3. Destroy all remaining infrastructure managed by this Terraform project.

   ```
   terraform destroy
   ```

The process of running these steps can be done using `make destroy`.

`
make build_lambda
`

1. Install the PyPI libraries `pymysql` and `sqlalchemy` locally in the path `~/hydra/iac/aws/batch/modules/lambda/function`.

   ```
   pip3 install pymysql sqlalchemy -t ./modules/lambda/function
   ```
2. Change directory into the path `~/hydra/iac/aws/batch/modules/lambda/function`, create a ZIP file called `batch_lambda.zip` compressing all existing files in this path, and change directory back into the path `~/hydra/iac/aws/batch`.

   ```
   cd ./modules/lambda/function; zip -r batch_lambda.zip .; cd ../../..
   ```

The process of running these steps can be done using `make build_lambda`.

## MLflow

[MLflow](https://mlflow.org/) is an open source platform that manages the machine learning lifecycle. In this infrastructure setup, a Docker container is used to run the MLflow tracking server, and is deployed using [ECS Fargate](https://aws.amazon.com/fargate/), where the Docker images will be stored using [ECR](https://aws.amazon.com/ecr/). MLflow logs are stored in an [RDS](https://aws.amazon.com/rds/) MySQL instance whose credentials are stored in [Secrets Manager](https://aws.amazon.com/secrets-manager/), and MLflow models are stored in an [S3](https://aws.amazon.com/s3/) bucket. Autoscaling is set up so that containers will be automatically deployed and destroyed based on demand. To setup this infrastructure, complete the following steps.

**NOTE**: In this infrastructure build, please ensure that when tracking jobs using a new experiment name, be sure to create the experiment using the MLflow UI _before_ tracking jobs under this experiment.

### Prerequisites
- Read and write access to all above mentioned services on your AWS account

### Getting Started

1. Configure your [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html).
2. Change directory into `~/hydra/iac/aws/mlflow`.
3. In `main.tf`, set the appropriate `bucket`, `region`, and `dynamodb_table` values to the remote backend that was created earlier. Set the `key` value to the path that the state and locks will be stored.
4. Create variable definitions file (`.tfvars`) with suited values or manually enter variable values on command line.
5. Initialize the Terraform project

   ```
   terraform init
   ```
6. In `docker_push.sh`, set the region and repository variables to use the desired values of your Docker image repository on ECR
7. **NOTE**: Step 8, 9, and 10  can be completed together by running `make start`.
8. Create the Docker image registry on ECR.

   ```
   terraform apply -target=module.container_repository.aws_ecr_repository.mlflow_container_repository
   ```
9. Push the local Dockerfile to ECR.

   ```
   bash docker_push.sh
   ```
10. Review and authorize changes to the remaining infrastructure.

    ```
    terraform apply
    ```

### Modules

#### container_repository

The `container_repository` is responsible for creating a Docker image registry using ECR.

Input Variables

| Name | Description | Type |
|------|-------------|------|
| mlflow\_container\_repository | Name of the Docker container registry to be created | `string` |
| scan\_on\_push | Scan docker image on push for vulnerabilities | `bool` |

Output Values

| Name | Description |
|------|-------------|
| container\_repository\_url | URL of the created Docker container registry |

#### permissions

The `permissions` module is responsible for creating an IAM role to complete the necessary tasks of ECS and a Security Group to control inbound and outbound traffic.

Input Variables

| Name | Description | Type |
|------|-------------|------|
| mlflow\_ecs\_tasks\_role | Name of the IAM role to be created | `string` |
| ecs\_task\_iam\_policy\_arn | IAM policies to attached to the created IAM role | `list(string)` |
| mlflow\_sg | Name of the security group to be created | `string` |
| vpc\_id | The ID of the VPC to be used for the security group | `string` |
| cidr\_blocks | List of CIDR blocks to allow ingress access | `list(string)` |

Output Values

| Name | Description |
|------|-------------|
| mlflow\_sg\_id | ID of the created security group |
| mlflow\_ecs\_tasks\_role\_arn | ARN of the created IAM role that will execute ECS tasks |

#### networking

The `networking` module is responsible for creating a database subnet group to be associated with an RDS instance.

Input Variables

| Name | Description | Type |
|------|-------------|------|
| rds\_subnet\_group\_name | Name of the database subnet group to be created | `string` |
| rds\_subnets | The IDs of the subnets attached to be attached to the RDS subnet group | `list(string)` |

Output Values

| Name | Description |
|------|-------------|
| db\_subnet\_group | Name of the created database subnet group |

#### secrets

The `secrets` module is responsible for randomly generating a username and password and then storing them in Secrets Manager.

Input Variables

| Name | Description | Type |
|------|-------------|------|
| username\_length | Number of characters in randomly generated username | `number` |
| password\_length | Number of characters in randomly generated password | `number` |
| username\_recovery\_window | Number of days before username secret can be deleted | `number` |
| password\_recovery\_window | Number of days before password secret can be deleted | `number` |
| username\_secret\_name | Name of the username secret | `string` |
| password\_secret\_name | Name of the password secret | `string` |

Output Values

| Name | Description |
|------|-------------|
| username | Randomly generated username |
| username\_arn | ARN of username secret |
| password | Randomly generated password |
| password\_arn | ARN of password secret |

#### load_balancing

The `load_balancing` module is responsible for creating an application load balancer to be used in AWS.

Input Variables

| Name | Description | Type |
|------|-------------|------|
| vpc\_id | The ID of the VPC to be used for the load balancer | `string` |
| lb\_name | Name of the application to be created | `string` |
| lb\_security\_groups | List of the security group IDs to be attached to the load balancer | `list(string)` |
| lb\_subnets | List of the subnets to be attached to the load balancer (must be at least two) | `list(string)` |
| lb\_target\_group | Name of the load balancer target group to be created | `string` |

Output Values

| Name | Description |
|------|-------------|
| lb\_target\_group\_arn | ARN of the created Load Balancer target group |

#### storage

The `storage` module is responsible for creating an RDS MySQL instance and S3 bucket to be the MLflow backend store and artifact store respectively.

Input Variables

| Name | Description | Type |
|------|-------------|------|
| mlflow\_artifact\_store | The name of the S3 bucket to be created | `string` |
| mlflow\_backend\_store\_identifier | The identifier of the RDS database to be created | `string` |
| allocated\_storage | The allocated storage of the RDS database to be created | `string` |
| storage\_type | The storage type of the RDS database to be created (in GiB) | `string` |
| db\_engine\_version | The engine version of the RDS MySQL database | `string` |
| db\_instance\_class | The instance class of the RDS database to be created | `string` |
| db\_default\_name | The name of the default database that is created in RDS | `string` |
| skip\_final\_snapshot | Whether a final snapshot is created immediately before the database is deleted | `bool` |
| db\_username | The admin username of the database | `string` |
| db\_password | The admin password of the database | `string` |
| db\_subnet\_group\_name | The name of the database subnet group | `string` |
| vpc\_security\_groups | The security groups associated with the database instance | `list(string)` |

Output Values

| Name | Description |
|------|-------------|
| db\_host | The hostname of the created RDS MySQL instance |
| db\_name | The name of the default database name of the RDS MySQL instance |
| s3\_bucket | The name of the created S3 bucket |

#### task_deployment

The `task_deployment` module is responsible for creating an ECS cluster, a Fargate task definition that runs an MLflow tracking service, and run an ECS service that uses deployed instances of this task.

Input Variables

| Name | Description | Type |
|------|-------------|------|
| aws\_region | AWS region | `string` |
| mlflow\_server\_cluster | Name of MLflow server cluster to be created | `string` |
| ecs\_service\_name | Name of ECS Fargate service name to be created | `string` |
| cloudwatch\_log\_group | Name of cloudwatch log group associated with service to be created | `string` |
| mlflow\_ecs\_task\_family | Name of the ECS task family to be created | `string` |
| container\_name | Name of the container to be run using a Fargate task | `string` |
| s3\_bucket\_name | Name of the S3 bucket that will be the artifact store | `string` |
| s3\_bucket\_folder | Name of the folder in the S3 bucket that will be used to store models | `string` |
| db\_name | Name of the database that will be used as the backend store | `string` |
| db\_host | Hostname of the database that will be used as the backend store | `string` |
| db\_port | Port of the database connection | `string` |
| docker\_image | URL of the docker image that will be used to run the task in Fargate | `string` |
| task\_memory | Total memory to be used by a single Fargate task (in MiB) | `number` |
| task\_cpu | Number of CPU units to be used by a single Fargate task | `number` |
| admin\_username\_arn | ARN of the RDS admin username secret | `string` |
| admin\_password\_arn | ARN of the RDS admin password secret | `string` |
| task\_role\_arn | ARN of the IAM task role | `string` |
| execution\_role\_arn | ARN of the IAM execution role | `string` |
| aws\_lb\_target\_group\_arn | ARN of the load balancer target group | `string` |
| ecs\_service\_subnets | Subnets to be used in the network configuration of the created ECS service | `list(string)` |
| ecs\_service\_security\_groups | Security groups to be attached to the created ECS service | `list(string)` |

Output Values

| Name | Description |
|------|-------------|
| ecs\_service\_name | Name of the created ECS service |
| ecs\_cluster\_name | Name of the created ECS cluster |

#### autoscaling

The `autoscaling` module is responsible for creating and attaching autoscaling policies based on CPU and memory utilization percentage.

| Name | Description | Type |
|------|-------------|------|
| server\_cluster\_name | Name of ECS cluster to create autoscaling policy in | `string` |
| ecs\_service\_name | Name of ECS service to create autoscaling policy in | `string` |
| min\_tasks | Minimum number of running tasks in ECS service | `number` |
| max\_tasks | Maximum number of running tasks in ECS service | `number` |
| memory\_autoscaling\_policy\_name | Name of memory autoscaling policy to be created | `string` |
| cpu\_autoscaling\_policy\_name | Name of CPU autoscaling policy to be created | `string` |
| memory\_autoscale\_in\_cooldown | Cooldown time for scale in based on memory metric (in seconds) | `number` |
| memory\_autoscale\_out\_cooldown | Cooldown time for scale out based on memory metric (in seconds) | `number` |
| memory\_autoscale\_target | Target value of memory utilization percentage in each task | `number` |
| cpu\_autoscale\_in\_cooldown | Cooldown time for scale in based on CPU metric (in seconds) | `number` |
| cpu\_autoscale\_out\_cooldown | Cooldown time for scale out based on CPU metric (in seconds) | `number` |
| cpu\_autoscale\_target | Target value of CPU utilization percentage in each task | `number` |

### Useful Commands
`
make start
`

To create an MLflow server running on ECS Fargate from scratch, there is a 3-step process involved:

1. Create the Docker image registry on ECR.
   ```
   terraform apply -target=module.container_repository.aws_ecr_repository.mlflow_container_repository
   ```
2. Push the local Dockerfile to ECR.

   ```
   bash docker_push.sh
   ```
3. Review and authorize changes to the remaining infrastructure.

   ```
   terraform apply
   ```

The process of running these steps can be done using `make start`.

`
make update_container
`

To update the base image that is used to run the MLflow server in ECS, there is a 3-step process involved:

1. Destroy the existing services and its dependent services.

   ```
   terraform destroy -target=module.task_deployment.aws_ecs_service.service
   ```
2. Push the local Dockerfile to ECR.

   ```
   bash docker_push.sh
   ```
3. Re-apply and authorize the changes to create the service in ECS.

   ```
   terraform apply
   ```

The process of running these steps can be done using `make update_container`.