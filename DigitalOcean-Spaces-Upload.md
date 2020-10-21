## 📟 &nbsp; Options included
- **DigitalOcean Connection:** Set the service endpoint for your connection. It's based on AWS configuration (only Access Key ID and Secret Key ID is required).
- **DigitalOcean Region:** The DigitalOcean datacenter region code containing the Spaces resource(s), e.g. nyc3, ams3, sgp1, etc.
- **Bucket Name:** The name of the bucket where the content will be uploaded.
- **Source Folder:** The source folder that the content pattern(s) will be run against. Root is assumed when empty.
- **Filename Patterns:** Glob patterns to select the file and folder content to be uploaded.
- **Target Folder:** The target folder (referred to as a key prefix in Spaces) in the bucket to contain the uploaded content. Root is assumed when empty.
- **Access Control (ACL):** The canned Access Control List (ACL) to apply to the uploaded content.
- **Flatten Folders:** Flatten the folder structure and copy all files into the specified target folder in the bucket.

Advanced Options:

- **Concurrency limit:** Specify how many files to upload simultaneously.
- **Retry failed limit:** Specify how many times to retry a failed upload.