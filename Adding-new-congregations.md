# Prerequisites

An AWS user account that has been added to the `admins` user group

# Commands

Run the following commands to:

#### Generate a new user group
```bash
aws iam create-group --group-name <group-name>
```

#### Generate a new user
```bash
aws iam create-user --user-name <username>
```

#### Add new user to user group
```bash
aws iam add-user-to-group --user-name <username> --group-name <group-name>
```

#### Create a new S3 bucket
```bash
aws s3 mb s3://bucket-name
```

#### Add S3 Access policy
```bash
aws s3api put-bucket-policy --bucket "$bucket" --policy '{"Version":"2012-10-17","Statement":[{"Sid":"AddPerm","Effect":"Allow","Principal":"*","Action":"s3:GetObject","Resource":"arn:aws:s3:::bucket-name/**"}]}'
```

#### Add inline policy to user group
```bash
aws iam put-group-policy --group-name <group-name> --cli-input-json '{"Version":"2012-10-17","Statement":[{"Sid":"Stmt1447023573000","Effect":"Allow","Action":["s3:DeleteObject","s3:GetObject","s3:ListAllMyBuckets","s3:ListBucket","s3:PutObject"],"Resource":["arn:aws:s3:::<bucket-name>/*"]}]}' --policy-name <policy-name>
```

