# Day 3 field report: ClaimDesk's server, built from code

## 1. Summary for Ramesh (4 to 6 lines)

Yes, we can rebuild ClaimDesk's entire server infrastructure from code whenever needed, and I proved this by destroying the running environment and recreating it from a clean handover folder in `0m48.440s` (plus about five minutes for the application to finish booting).
Right now, only the single approved operator address defined in our configuration can open the ClaimDesk web page, while every other address on the internet is blocked at the firewall level.
When a test rule temporarily opened port 80 to the public internet (`0.0.0.0/0`), Terraform immediately detected the unauthorized change and locked the firewall back down.
Everything running in AWS matches our saved configuration files with zero manual changes left behind.

## 2. What I did

### Job A: a home for claim documents

- **My "Plan: ..." line:**
  `Plan: 1 to add, 0 to change, 0 to destroy.` (when creating `aws_s3_bucket.documents` on its own, and `Plan: 3 to add, 0 to change, 0 to destroy.` when provisioning the full ClaimDesk stack together).
- **Why it matters to Meridian:**
  - ClaimDesk handles customer claim photos and supporting documents, which should never sit loosely on a temporary application server or be exposed publicly.
  - By defining an AWS S3 bucket (`aws_s3_bucket.documents`) directly inside `storage.tf`, Meridian gets a dedicated, repeatable storage location with public access blocked by default.
  - Every time the infrastructure is spun up from code, the storage and privacy rules are applied identically without relying on anyone clicking manual checkboxes in the AWS console.

### Job B: somebody left the door open

- **What `terraform plan` showed me (one or two lines):**
  `~ resource "aws_security_group" "door"` with a `-` sign in front of `cidr_blocks = ["0.0.0.0/0"]` on TCP port 80, ending with `Plan: 0 to add, 1 to change, 0 to destroy.`
  This showed configuration drift—a real-world firewall rule added manually in AWS outside of our Terraform code.
- **What I would ask before closing the door at a real client:**
  - At a real client like Meridian Mutual, I would **close the `0.0.0.0/0` rule immediately** without waiting, because leaving port 80 open to the entire public internet exposes an internal claims portal to anyone scanning the web.
  - Right after locking the firewall back down with `terraform apply`, I would ask the engineering team and security lead who added the manual rule, what business reason or demo prompted it, and whether we should add a single approved partner or office address into the Terraform configuration properly so it is tracked and auditable.

### Job C: the handover test

- **How long the rebuild took:**
  `0m48.440s` (`real 0m48.440s`, `user 0m9.583s`, `sys 0m2.505s`) for Terraform to provision the security group, S3 documents bucket, and EC2 server, plus about 5 minutes for the server's startup script (`user_data`) to install Docker, build the ClaimDesk container image, start PostgreSQL, and bring the web interface online.
- **What came back, and what did not:**
  - **What came back:** The entire infrastructure came back cleanly from a fresh `~/handover/server` folder using only the repository code and `storage.tf`—including the firewall (`claimdesk-door`), the private documents bucket (`claimdesk-documents-47fe93d0b7ca27d6a87e84f5b2`), the EC2 virtual machine (`claimdesk-server`), and the live ClaimDesk FastAPI application.
  - **What did not come back:** When I tested `GET /claims` in the Swagger interface, it returned an empty list (`[]`), meaning the test claim created earlier did not survive the rebuild.
  - **What this proves:** Infrastructure code recreates servers, networks, and empty containers—not customer data. For a real client, customer claims must live outside the EC2 server in a managed database (such as Amazon RDS or DynamoDB) with automated backups and deletion protection enabled so replacing a server never erases records.

## 3. One risk I see

The biggest operational risk in this current setup is that ClaimDesk runs its PostgreSQL database (`claims-db` Docker container) directly inside the EC2 server's local disk, while any edit to the server's startup script (`user_data`) forces Terraform to destroy and recreate the entire EC2 instance.
During Job D, I tested what happens when someone makes a tiny, harmless-looking edit—changing `app_env` from `"dev"` to `"demo"` in `terraform.tfvars`.
Because `app_env` is injected into `user_data`, `terraform plan` did not update the server in place (`~`); instead, it flagged:
`-/+ resource "aws_instance" "claimdesk" must be replaced` (`# forces replacement`) and `Plan: 1 to add, 0 to change, 1 to destroy.`
At a real client, if an engineer ran `terraform apply` without carefully reading that `-/+` symbol, Terraform would terminate the live virtual machine and permanently wipe every insurance claim stored inside its local database.
Before applying any infrastructure change, I would always inspect `terraform plan` specifically for `-/+` replacements, and before going live with real customer claims, I would move the database off the EC2 host into a managed database service with automated snapshots.

## 4. How I used AI

- **The most useful question I asked, and what I learned:**
  - When I ran the Job B AWS CLI command to simulate opening the firewall (`aws ec2 authorize-security-group-ingress`), it failed with `InvalidGroup.NotFound` even though `terraform state list` clearly showed `aws_security_group.door` existed.
  - I asked why AWS could not find a security group that Terraform had just created, and I learned that Terraform was deploying resources into `ap-south-1` (Mumbai) while the default AWS CLI configuration in my terminal was querying a different region.
  - Adding `--region ap-south-1` targeted the exact regional endpoint where the security group lived and returned `"Return": true`.
- **One thing the AI told me that I checked in my own terminal, and what I found:**
  - The AI explained that cloning the repository into `~/handover` would not overwrite or disturb my existing repository files, and that changing `app_env` in `terraform.tfvars` would trigger a full server replacement (`-/+`) rather than an in-place update (`~`).
  - I verified both in my own terminal: cloning into `/home/ubuntu/handover` and copying `storage.tf` built an independent stack cleanly, and appending `app_env = "demo"` produced `user_data # forces replacement` (`Plan: 1 to add, 0 to change, 1 to destroy`), which I immediately reverted using `sed -i '$d' terraform.tfvars` until `terraform plan` confirmed `No changes. Your infrastructure matches the configuration.`

## 5. One problem I hit

During Job C, when I ran `time terraform apply` inside the fresh `/home/ubuntu/handover/server` folder to simulate a new engineer rebuilding the environment, Terraform stopped partway through with:
`Error: creating Security Group (claimdesk-door): ... api error InvalidGroup.Duplicate: The security group 'claimdesk-door' already exists for VPC 'vpc-0a898290741256f03'`.
This happened because my earlier infrastructure had been created under the `root` user inside `/root/fde/server` and had not been destroyed before I switched to the `ubuntu` user in `/home/ubuntu/handover/server`, so AWS refused to create a second security group with the exact same name in the same VPC.
To fix it cleanly:
1. I first ran `terraform destroy` inside `/home/ubuntu/handover/server` to remove the single S3 bucket that had been created before the error stopped execution.
2. Next, I switched to `root` (`sudo -i`) and ran `terraform destroy` inside `/root/fde/server`, which cleanly removed all three original resources (`Destroy complete! Resources: 3 destroyed.`).
