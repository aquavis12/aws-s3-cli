# Amazon EFS hands-on: mount, share, replicate

Step by step: create EFS, mount on two EC2 instances, cross-Region replication (read-only replica), failover. Use a test account and delete everything after the demo. Do not commit real file system IDs or account IDs.

YouTube: [V Cloud AI](https://www.youtube.com/@v-cloud-ai) · Video: [EFS](https://youtu.be/_igsK8uCotM)

## Flow

```mermaid
flowchart LR
  A[EC2 #1 Region A] -->|NFS 2049| M1[(EFS primary)]
  B[EC2 #2 Region A] -->|NFS 2049| M1
  M1 -->|async replication| R[(EFS replica Region B, read-only)]
  C[EC2 Region B] -->|read only| R
  R -.->|delete replication = failover| W[Replica becomes writable]
```

## 1. What you will build

1. Create an EFS file system and mount it on EC2 instance #1. Write a file.
2. Launch EC2 instance #2, mount the same EFS, and see the same file.
3. Replicate the file system to another Region (with an EC2 instance already there) and read from it.
4. Try to write to the replica (it fails, it is read-only), then fail over so it becomes writable.

**Key idea.** EFS speaks NFS and works with Linux. AWS docs say using EFS with Microsoft Windows-based EC2 instances is not supported. For Windows use Amazon FSx for Windows File Server.

## 2. Before you start

- A test AWS account and an IAM user or role (not root). Never paste access keys on screen.
- Two Regions. Example: primary `us-east-1`, replica `us-west-2`. Use any pair you like.
- A Linux EC2 instance in each Region (Amazon Linux). Same VPC for instance #1 and #2.
- Security groups (from the EFS docs): the EC2 instance security group needs outbound TCP 2049 to the mount target security group. The mount target security group needs inbound TCP 2049 from the EC2 instance security group.

## 3. Create the EFS file system

In the console: EFS, then **Create file system**, then **Customize**.

- Name: `demo-efs`
- File system type: **Regional** (stores data across multiple AZs). One Zone stores data in one AZ only.
- Performance mode: **General Purpose**. Throughput mode: **Elastic** (the recommended default).
- Turn on encryption at rest (it must be set at creation).
- Network: pick your VPC. Create one mount target per AZ you use, and attach the security group that allows TCP 2049.

Note the file system ID (looks like `fs-0123456789abcdef0`).

## 4. Mount on EC2 instance #1

Connect by SSH or EC2 Instance Connect. These commands run on the Linux instance (bash), not in PowerShell.

```bash
sudo dnf install -y amazon-efs-utils   # EFS mount helper (use yum on Amazon Linux 2)
sudo mkdir /mnt/efs                    # create the mount point
sudo mount -t efs -o tls fs-0123456789abcdef0:/ /mnt/efs   # mount; tls encrypts data in transit
df -h /mnt/efs                         # confirm it is mounted
echo "hello from instance 1" | sudo tee /mnt/efs/hello.txt # write a file
cat /mnt/efs/hello.txt                 # read it back
```

If the mount hangs, check the security group rules for port 2049 first.

## 5. Mount on EC2 instance #2

Run the same four commands (install, mkdir, mount, ls) on the second instance, with the same file system ID.

```bash
sudo dnf install -y amazon-efs-utils   # install the mount helper
sudo mkdir /mnt/efs                    # create the mount point
sudo mount -t efs -o tls fs-0123456789abcdef0:/ /mnt/efs   # mount the SAME file system
cat /mnt/efs/hello.txt                 # you see the file written from instance 1
echo "hello from instance 2" | sudo tee -a /mnt/efs/hello.txt   # append a line
```

On instance #1 run `cat /mnt/efs/hello.txt` again. Both lines are there. That is the whole point of EFS: one shared file system.

## 6. Throughput modes: what "Provisioned" means

| Mode | How it works | Use when |
|---|---|---|
| Elastic (recommended) | Scales automatically. You pay for data read and written. | Spiky or unpredictable load. |
| Provisioned | You set a throughput level, independent of file system size. You pay for the throughput you provision above the included baseline. | You know your requirement, or you drive 5% or more of average-to-peak. |
| Bursting | Base throughput is 50 KiBps per GiB stored. Burst credits build up and are used. | Throughput that scales with storage. |

After you switch to Provisioned or change the amount, for 24 hours you cannot switch back to Elastic or Bursting and cannot decrease the amount. So do not demo it on a real workload.

## 7. Cross-Region replication

1. EFS console, open `demo-efs`, tab **Replication**, **Create replication**.
2. Choose the destination Region (for example `us-west-2`) and **new file system**. EFS creates a new **read-only** destination file system and copies data and metadata.
3. Wait for the initial sync. Data is not accessible on the destination until it finishes. Watch the CloudWatch metric `TimeSinceLastSync`.

CLI option (run in PowerShell with the AWS CLI; verify the syntax with `aws efs create-replication-configuration help`):

```powershell
aws efs create-replication-configuration --source-file-system-id fs-0123456789abcdef0 --destinations Region=us-west-2 --region us-east-1   # start replication to a new file system in us-west-2
aws efs describe-replication-configurations --region us-east-1   # check replication status
```

RPO is 15 minutes for most file systems (longer with more than 100 million files or files larger than 100 GB).

## 8. Read from the replica in the other Region

On the EC2 instance that already exists in the replica Region:

1. Make sure the replica has a mount target in a subnet in that Region, and the security group allows TCP 2049. (Check the file system **Network** tab. Add a mount target if there is none.)
2. Mount it with the replica file system ID:

```bash
sudo dnf install -y amazon-efs-utils   # install the mount helper
sudo mkdir /mnt/efs-replica            # mount point
sudo mount -t efs -o tls fs-0replica1234567890:/ /mnt/efs-replica   # mount the replica
ls /mnt/efs-replica                    # you see the replicated files
cat /mnt/efs-replica/hello.txt         # read the data
echo "test" | sudo tee /mnt/efs-replica/new.txt   # this FAILS: the replica is read-only
```

## 9. Fail over so the replica becomes writable

AWS docs: during replication the destination is read-only. To use it, delete the replication configuration. After it is deleted the replica becomes writable. This can take several minutes. EFS may put some data in a `lost+found` folder at the root.

```powershell
aws efs delete-replication-configuration --source-file-system-id fs-0123456789abcdef0 --region us-east-1   # failover: ends replication, makes the replica writable
```

Then retry the write on the replica instance. It works now.

**Fail back.** To discard changes made on the replica, re-create replication from the original primary to the replica. To keep them, create a replication from the replica back to the primary and wait for it to finish, then delete it.

## 10. Bonus (2-3 min): Access points and file system policy

**Access point** = an application-specific entry point into the file system. It can enforce a user identity (POSIX user and groups) and a different root directory, so a client only sees that directory and below. **File system policy** = a resource policy on the file system. The default policy does not use IAM and gives full access to any anonymous client that can reach a mount target. Actions: `elasticfilesystem:ClientMount` (read-only), `ClientWrite` (write), `ClientRootAccess` (root).

### Demo A: access point

1. EFS console, open `demo-efs`, tab **Access points**, **Create access point**.
2. Name `app1`, root directory path `/app1`, POSIX user ID `1001`, group ID `1001`, root directory creation permissions owner `1001`, group `1001`, permissions `0755`.
3. Copy the access point ID (`fsap-...`). You need at least one mount target before using access points.

```bash
sudo mkdir /mnt/app1                                                                  # mount point for the access point
sudo mount -t efs -o tls,iam,accesspoint=fsap-0123456789abcdef0 fs-0123456789abcdef0:/ /mnt/app1   # mount THROUGH the access point (iam needs a role with ClientMount/ClientWrite)
echo "from app1" > /mnt/app1/a.txt                                                    # write as POSIX user 1001
ls -ln /mnt/app1                                                                      # owner shows 1001:1001
ls /mnt/efs/app1                                                                      # on the normal mount, a.txt is inside the /app1 folder
```

The point: through the access point the client sees only `/app1` as its root, and every file is owned by user 1001.

### Demo B: file system policy

1. EFS console, `demo-efs`, tab **File system policy**, **Edit**.
2. Tick **Prevent anonymous access** (the console also offers options to enforce read-only access and to prevent root access). Save.
3. Test from the instance:

```bash
sudo umount /mnt/efs                                                   # unmount the old mount first
sudo mount -t efs -o tls fs-0123456789abcdef0:/ /mnt/efs               # without iam: access denied by server
sudo mount -t efs -o tls,iam fs-0123456789abcdef0:/ /mnt/efs           # with iam and a role that has ClientMount: works
```

This is the same error you see when a file system has a policy and your mount does not use IAM, or the instance role is not allowed. To go back to the default, delete the policy in the console.

Use the mount helper for IAM authorization (`-o iam`). You need an IAM role attached to the EC2 instance (for example the managed policy `AmazonElasticFileSystemClientReadWriteAccess`).

Not verified: the exact console labels and the access point creation fields (I did not read those pages), and example policy JSON. Check the EFS console while recording.

## 11. Clean up

Delete the replication configuration first (you cannot delete a file system that is part of one). Then unmount (`sudo umount /mnt/efs`), delete both file systems and their mount targets, and terminate the EC2 instances.

## 12. Interview one-liners

- EFS = managed NFS for Linux. Windows uses FSx for Windows File Server (SMB).
- Elastic throughput is the default. Provisioned is for known, steady throughput needs.
- Replica is read-only until you delete the replication (failover).
- Access point = enforced root directory and POSIX user for an app. File system policy = IAM resource policy; default is open to anonymous clients.
- Replication is asynchronous, with a 15 minute RPO for most file systems.
