# MiniStack Setup & Quickstart

[MiniStack](https://github.com/ministackorg/ministack) is a lightweight, open-source AWS emulator that runs locally in Docker with no auth token or license required.

## 1. Prerequisites

`awscli2` and the `awslocal` shell alias are configured in this Nix flake:
- `awscli2` in `home-manager/users/samandar.nix`
- `awslocal` (`aws --endpoint-url=http://localhost:4566`) in `home-manager/modules/zsh.nix`

## 2. Configure Dummy AWS Credentials

MiniStack does not validate credentials, but `aws` CLI requires them to be set:

```bash
aws configure set aws_access_key_id test
aws configure set aws_secret_access_key test
aws configure set region us-east-1
```

## 3. Start MiniStack

From this directory (`~/nixconf/custom/ministack`):

```bash
docker compose up -d
```

Check that it is running:

```bash
docker compose ps
```

## 4. Try It Out

Use `awslocal` (or `aws --endpoint-url=http://localhost:4566`) to interact with local AWS services:

### S3
```bash
# Create a bucket
awslocal s3 mb s3://practice-bucket

# Upload a file
echo "hello ministack" > hello.txt
awslocal s3 cp hello.txt s3://practice-bucket/

# List bucket contents
awslocal s3 ls s3://practice-bucket/
```

### SQS
```bash
# Create a queue
awslocal sqs create-queue --queue-name practice-queue

# Send a message
awslocal sqs send-message \
  --queue-url http://localhost:4566/000000000000/practice-queue \
  --message-body "hello from sqs"

# Receive the message
awslocal sqs receive-message \
  --queue-url http://localhost:4566/000000000000/practice-queue
```

### DynamoDB
```bash
# Create a table
awslocal dynamodb create-table \
  --table-name Users \
  --attribute-definitions AttributeName=UserId,AttributeType=S \
  --key-schema AttributeName=UserId,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST

# List tables
awslocal dynamodb list-tables
```

## 5. Stop MiniStack

```bash
docker compose down
```
