## AWS

[Terraform](https://www.terraform.io/) is used to create the underlying infrastructure to support Hydra.

### Remote State

When working collaboratively on a Terraform project, it is recommended to use remote state and lock files. Remote storage of the state and locks should be done before provisioning the infrastructure. Accomplishing this can be done using a S3 bucket and DynamoDB table to store the state and locks of a Terraform project respectively. To set up this remote backend, complete the following steps.

1. Change directory into `~/hydra/iac/aws/remote_state`.
2. Create variable definitions file (`.tfvars`) with suited values or manually enter variable values on command line.

    #### Input Variables

    | Name | Description | Type |
    |------|-------------|------|
    | remote\_state\_bucket\_name | The name of the bucket that stores the remote state of a Terraform project | `string` |
    | remote\_locks\_dynamodb\_name | The name of the DynamoDB table that stores the remote locks of a Terraform project | `string` |
    | remote\_locks\_read\_capacity | The read capacity of the DynamoDB table that stores the remote locks of a Terraform project | `number` |
    | remote\_locks\_write\_capacity | The write capacity of the DynamoDB table that stores the remote locks of a Terraform project | `number` |

3. Initialize the Terraform project.

   ```
   terraform init
   ```
4. Review changes that will be made to infrastructure.

   ```
   terraform plan
   ```
5. Apply and authorize changes to infrastructure.

   ```
   terraform apply
   ```

### MLflow

[MLflow](https://mlflow.org/) is an open source platform that manages the machine learning lifecycle. In this infrastructure setup, a Docker container is used to run the MLflow tracking server, and is deployed using [ECS Fargate](https://aws.amazon.com/fargate/), where the Docker images will be stored using [ECR](https://aws.amazon.com/ecr/). MLflow logs are stored in an [RDS](https://aws.amazon.com/rds/) instance whose credentials are stored in [Secrets Manager](https://aws.amazon.com/secrets-manager/), and MLflow models are stored in an [S3](https://aws.amazon.com/s3/) bucket. Autoscaling is set up so that containers will be automatically deployed and destroyed based on demand.