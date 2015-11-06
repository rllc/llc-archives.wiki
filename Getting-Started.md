# Requesting a key
Fill out the form [here](https://docs.google.com/forms/d/1xOk9luChBXqz_e6zU_dzX4r2DNQbBwP4DhezVQgUPLY/viewform?usp=send_form) to request an amazon s3 bucket to be created on your behalf.

# Downloading the amazon client
Download and install the amazon command line client per the instructions on the [download page](https://aws.amazon.com/cli/)

### :warning: TODO : explain briefly what this client does

# Configuring the client
Once the client is installed, run 
```bash
aws configure
```

enter your access key id and secret access key
```bash
$ aws configure
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
Default region name [None]: us-west-2
Default output format [None]: json
```

### :warning: TODO : Where does the user get the AWS access key and AWS secret access key?

# Directory Structure
You are free to store your files in whatever directory structure you wish. The amazon S3 client has a synchronization tool that will examine a local directory and sync it with a remote amazon S3 bucket.

Rockford has the following directory structure:

```
/ Sermons
    |----2015
           |---- 20150403_FLast.mp3
           |---- 20150503_FLast.mp3
           |---- 20150603_FLast.mp3
    |----2014
           |---- 20140103_FLast.mp3
```

### :warning: TODO : Explain directory structure more fully, and how the sync process works

### :warning: TODO : Document desired MP3 metadata field usage

# Uploading Sermons
use the `aws` client to synch a local directory full of files to your remote bucket on amazon.

### Example sync command
```bash
aws s3 sync "C:/Sermons/" s3://bucket/ --recursive --exclude "*" --include "*.mp3"
```

:warning: :exclamation: **Note** : this is a one time operation - you will need to run this command each time you have new files to upload. This can be automated by scheduling this task to be executed on a timer.

See the [amazon documentation](https://docs.aws.amazon.com/cli/latest/reference/s3/index.html) for further instructions

### :warning: TODO : Add instructions for windows scheduled tasks (see https://github.com/rllc/llc-archives/issues/20)
### :warning: TODO : Add instructions for linux scheduled tasks (see https://github.com/rllc/llc-archives/issues/20)

# Linking to the archived sermons webpage

### :warning: TODO : document how to link to archived sermons webpage


