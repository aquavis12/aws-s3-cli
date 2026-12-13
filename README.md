# AWS S3 CLI Hands-On: Presigned URL, Multipart Upload and MFA Delete

Commands used in the V Cloud AI video (Telugu).

- YouTube channel: https://www.youtube.com/@v-cloud-ai
- Website: https://vishnurachapudi.com
- Video: https://youtu.be/to_V0LhpL7E?si=buxpL27DhmARxPTH

## What this covers

1. S3 CLI basics: `mb`, `cp`, `ls`, `sync`, `rb`
2. Presigned URLs: console (1 minute to 12 hours) vs AWS CLI (up to 7 days)
3. Automatic multipart upload with `aws s3 cp` (and an optional manual walkthrough)
4. MFA Delete: enable as root, see it block a version delete, disable it

## Read this first (safety)

- Use a **test bucket and a test account**. Do not run the MFA Delete part on a bucket you care about.
- **Only the root user can enable MFA Delete**, and only through the CLI or API (not the console). It cannot be combined with lifecycle configurations, so use a fresh bucket.
- A presigned URL works for **anyone who has it** until it expires. Treat it like a secret.
- A presigned URL made with **temporary credentials** (role, SSO, `aws login`) expires when those credentials expire. For the full 7 days, create it with IAM user credentials.
- Never paste access keys, account IDs or MFA codes into public places. Replace every placeholder (PASTE_..., ACCOUNT, NEWCODE) with your own values.
- Delete demo buckets and URLs after recording.

## Commands are for PowerShell

All commands below are PowerShell. On Linux or macOS see "Linux / macOS differences" at the end.
In PowerShell use `curl.exe` (plain `curl` is an alias for another command), and put values with commas in quotes.

---

## 0. Setup

```powershell
aws --version                                   # need 2.32.0 or later for "aws login" (used in section 5)
$env:AWS_REGION = "us-east-1"                   # region for the demo
$B = "vcloudai-demo-$(Get-Random)"              # unique bucket name
aws sts get-caller-identity                     # confirm which identity you are using
```

## 1. mb, cp, ls

```powershell
aws s3 mb s3://$B                                           # make bucket
Set-Content report.txt "secret report"                      # create a small file
aws s3 cp report.txt s3://$B/report.txt                     # upload
aws s3 ls                                                   # list all buckets
aws s3 ls s3://$B --human-readable                          # list objects in the bucket
curl.exe "https://$B.s3.$($env:AWS_REGION).amazonaws.com/report.txt"   # AccessDenied: the object is private
```

## 2. Presigned URL

Console: S3 > open the object > Object actions > Share with a presigned URL.
The console allows **1 minute to 12 hours**.

CLI (use IAM user credentials for the longest lifetime):

```powershell
$url = aws s3 presign s3://$B/report.txt --expires-in 30     # URL valid for 30 seconds
$url                                                         # print it
curl.exe "$url"                                              # works: returns the file
Start-Sleep 35                                               # wait for expiry
curl.exe "$url"                                              # expired error
aws s3 presign s3://$B/report.txt --expires-in 604800        # 604800 seconds = 7 days (CLI maximum)
```

`--expires-in` defaults to 3600 seconds (1 hour). `aws s3 presign` creates a download (GET) URL.

### Optional: reject old signatures with a bucket policy

This denies any presigned request whose signature is older than 10 minutes (600000 ms).

```powershell
@"
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "DenyOldSignatures",
    "Effect": "Deny",
    "Principal": {"AWS": "*"},
    "Action": "s3:*",
    "Resource": "arn:aws:s3:::$B/*",
    "Condition": {"NumericGreaterThan": {"s3:signatureAge": "600000"}}
  }]
}
"@ | Set-Content -Encoding ascii policy.json
aws s3api put-bucket-policy --bucket $B --policy file://policy.json    # apply the policy
aws s3api delete-bucket-policy --bucket $B                              # remove it when done
```

## 3. Multipart upload

How it works: a big file is split into parts (each at least 5 MB, except the last), the parts upload in parallel, then S3 joins them into one object. If the upload stops, only the failed part needs to be re-sent.

### 3a. Automatic (what `aws s3 cp` does for you)

```powershell
$bytes = New-Object byte[] 40MB                           # empty 40 MB buffer
(New-Object Random).NextBytes($bytes)                     # fill with random data
[IO.File]::WriteAllBytes("$PWD\big.bin", $bytes)          # save as big.bin
aws configure set default.s3.multipart_threshold 16MB     # files above 16 MB are split into parts
aws configure set default.s3.multipart_chunksize 8MB      # each part is 8 MB
aws s3 cp big.bin s3://$B/big-auto.bin                    # upload; the CLI splits and parallelises
aws s3api head-object --bucket $B --key big-auto.bin --query ETag --output text   # an ETag ending in -5 (or similar) means it was uploaded in parts
```

CLI defaults: `max_concurrent_requests` 10, `multipart_threshold` 8MB, `multipart_chunksize` 8MB.
Docs example for bigger transfers:

```powershell
aws configure set default.s3.max_concurrent_requests 20
aws configure set default.s3.multipart_threshold 64MB
aws configure set default.s3.multipart_chunksize 16MB
```

### 3b. Optional: manual multipart (what happens behind the scenes)

Three commands matter: `create-multipart-upload` (get an UploadId), `upload-part` (send each part, get an ETag), `complete-multipart-upload` (join the parts).

```powershell
$r = New-Object Random                                    # random generator
$p1 = New-Object byte[] 6MB                               # part 1 buffer (parts must be at least 5 MB)
$r.NextBytes($p1)
[IO.File]::WriteAllBytes("$PWD\part_00", $p1)             # save as part_00
$p2 = New-Object byte[] 6MB                               # part 2 buffer
$r.NextBytes($p2)
[IO.File]::WriteAllBytes("$PWD\part_01", $p2)             # save as part_01

aws s3api create-multipart-upload --bucket $B --key manual.bin    # returns UploadId (the receipt number)
$UploadId = "PASTE_UPLOAD_ID"                             # keep it in a variable
aws s3api list-multipart-uploads --bucket $B              # uploads started but not finished

aws s3api upload-part --bucket $B --key manual.bin --part-number 1 --body part_00 --upload-id $UploadId   # send part 1, returns its ETag
aws s3api upload-part --bucket $B --key manual.bin --part-number 2 --body part_01 --upload-id $UploadId   # send part 2, returns its ETag
aws s3api list-parts --bucket $B --key manual.bin --upload-id $UploadId                                   # parts received so far
```

Create `parts.json` with the two ETags (paste them without the outer quotes shown by the CLI):

```powershell
@'
{"Parts":[
 {"PartNumber":1,"ETag":"\"PASTE_ETAG_1\""},
 {"PartNumber":2,"ETag":"\"PASTE_ETAG_2\""}
]}
'@ | Set-Content -Encoding ascii parts.json

aws s3api complete-multipart-upload --bucket $B --key manual.bin --upload-id $UploadId --multipart-upload file://parts.json   # join the parts
aws s3 ls s3://$B --human-readable                        # manual.bin appears as one 12 MB object
```

Cancel instead of completing (also deletes the parts already sent):

```powershell
aws s3api abort-multipart-upload --bucket $B --key manual.bin --upload-id $UploadId
```

Tip: unfinished multipart uploads keep costing storage. Add a lifecycle rule to abort incomplete multipart uploads on buckets you use for large transfers (not on the MFA Delete bucket below).

## 4. sync

```powershell
mkdir demo                                                # local test folder
Set-Content demo\f1.txt "1"
Set-Content demo\f2.txt "2"
aws s3 sync demo s3://$B/demo --dryrun                    # preview, nothing is uploaded
aws s3 sync demo s3://$B/demo                             # upload
Set-Content demo\f3.txt "3"
aws s3 sync demo s3://$B/demo                             # only the new file is uploaded
Remove-Item demo\f1.txt
aws s3 sync demo s3://$B/demo --delete --dryrun           # preview what --delete would remove
```

## 5. Clean up the demo bucket (rb)

```powershell
aws s3 rb s3://$B --force                                 # delete all objects, then the bucket
Remove-Item report.txt, big.bin, part_00, part_01, parts.json, policy.json -ErrorAction SilentlyContinue
Remove-Item demo -Recurse
aws configure set default.s3.multipart_threshold 8MB      # back to defaults
aws configure set default.s3.multipart_chunksize 8MB
```

## 6. MFA Delete (root only)

Sign in to the CLI as root with console credentials (no access keys needed). Add `--remote` if the machine has no browser.

```powershell
aws login --profile root-demo
$env:AWS_PROFILE = "root-demo"
aws sts get-caller-identity
$ACC = aws sts get-caller-identity --query Account --output text
$M = "arn:aws:iam::${ACC}:mfa/root-account-mfa-device"    # virtual MFA device ARN format from the AWS docs
$M                                                        # physical key? use its serial number instead
```

Create a fresh bucket (no lifecycle rules) and two versions of one object:

```powershell
$BM = "vcloudai-mfa-$(Get-Random)"
aws s3 mb s3://$BM
aws s3api put-bucket-versioning --bucket $BM --versioning-configuration Status=Enabled     # versioning first
Set-Content a.txt "v1"
aws s3 cp a.txt s3://$BM/a.txt
Set-Content a.txt "v2"
aws s3 cp a.txt s3://$BM/a.txt
aws s3api list-object-versions --bucket $BM --query 'Versions[].[Key,VersionId,IsLatest]' --output table
```

Enable MFA Delete (replace 123456 with the current 6-digit code; the value is: device ARN, a space, the code):

```powershell
aws s3api put-bucket-versioning --bucket $BM --versioning-configuration "Status=Enabled,MFADelete=Enabled" --mfa "$M 123456"
aws s3api get-bucket-versioning --bucket $BM              # MFADelete: Enabled
```

Try to delete an old version (the one where IsLatest is false):

```powershell
$VID = "PASTE_OLD_VERSION_ID"
aws s3api delete-object --bucket $BM --key a.txt --version-id $VID                       # fails: MFA required
aws s3api delete-object --bucket $BM --key a.txt --version-id $VID --mfa "$M NEWCODE"    # works with a fresh code
```

Disable MFA Delete (fresh code again):

```powershell
aws s3api put-bucket-versioning --bucket $BM --versioning-configuration "Status=Enabled,MFADelete=Disabled" --mfa "$M NEWCODE"
aws s3api get-bucket-versioning --bucket $BM
```

Clean up (MFA Delete must be disabled first):

```powershell
aws s3api list-object-versions --bucket $BM --query '{Objects: Versions[].{Key:Key,VersionId:VersionId}}' --output json | Out-File -Encoding ascii v.json
aws s3api delete-objects --bucket $BM --delete file://v.json
aws s3 rb s3://$BM
Remove-Item a.txt, v.json
Remove-Item Env:AWS_PROFILE
aws logout --profile root-demo
```

## Linux / macOS differences

| PowerShell | bash |
|---|---|
| `$env:AWS_REGION = "us-east-1"` | `export AWS_REGION=us-east-1` |
| `$B = "vcloudai-demo-$(Get-Random)"` | `export B=vcloudai-demo-$RANDOM` |
| `curl.exe` | `curl` |
| `Start-Sleep 35` | `sleep 35` |
| `Set-Content report.txt "secret report"` | `echo "secret report" > report.txt` |
| create 40 MB file with .NET | `head -c 40M /dev/urandom > big.bin` |
| split into parts | `split -b 6M -d small.bin part_` |
| `Remove-Item` | `rm -rf` |
| `"${ACC}"` | `$ACC` |
| quote `"Status=Enabled,MFADelete=Enabled"` | no quotes needed |

## Docs

- Presigned URLs: https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html
- aws s3 presign: https://docs.aws.amazon.com/cli/latest/reference/s3/presign.html
- S3 MFA Delete: https://docs.aws.amazon.com/AmazonS3/latest/userguide/MultiFactorAuthenticationDelete.html
- S3 Versioning: https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html
- AWS CLI S3 configuration: https://docs.aws.amazon.com/cli/latest/topic/s3-config.html
- aws login (console credentials): https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html

## Follow

YouTube: https://www.youtube.com/@v-cloud-ai | Website: https://vishnurachapudi.com
