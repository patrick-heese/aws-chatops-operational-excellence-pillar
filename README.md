# ChatOps on AWS (Operational Excellence Pillar)  
An **operations-focused** workflow that brings AWS operations into **Slack** using **Amazon Q Developer in chat applications**. The system routes **CloudWatch Alarms** and **EventBridge** events to **SNS → Slack**, and it enables **scoped, auditable** actions (e.g., invoking a Lambda) directly from chat. A simple **CloudFront + OAC + S3** dashboard is included as a proof-of-concept UI.  

## Architecture Overview  
![Architecture Diagram](assets/architecture-diagram.png)  
*Figure 1: ChatOps - Operational Excellence Focused Architecture*  

### Legend (callouts)  
1. **ChatOps workflow** - Centralizing operations in **Slack via Amazon Q Developer** for faster, auditable response.  
2. **Real-time alarms** - **CloudWatch Alarms → SNS → Q → Slack** surfaces issues immediately to the team.  
3. **Event-driven visibility** - **EventBridge (EC2 state changes) → SNS** unifies lifecycle signals with alarms.  
4. **Safe automation** - **Slack → Q → Lambda** runs scoped remediation; executions are logged for traceability.  
5. **Decoupled hub** - **SNS** fans out to Slack (and email), enabling new subscribers without code changes.  
6. **Private dashboard path** - **CloudFront + OAC** serves a **private S3** origin over HTTPS (S3 never public).  
 
> **Solid** arrows = data path (CloudFront ↔ S3). **Dashed** arrows = control/ops (chat, alarms, events, invokes).  

## Skills Applied  
- Designing **ChatOps** workflows that shorten MTTR with in-channel visibility and actions.  
- Automating provisioning with **CloudFormation** and parameterized feature toggles.  
- Implementing **least-privilege IAM** for the channel role (read-only + scoped Lambda invoke/logs).  
- Configuring **CloudWatch & EventBridge** to emit actionable, routed alerts.  
- Validating operations through Slack commands, SNS test messages, and controlled CPU stress tests.  

## Features (operations-focused)  
- **Real-time alerting:** CloudWatch Alarms + EventBridge → SNS → Slack (Amazon Q).  
- **Scoped remediation:** Invoke a demo Lambda from Slack; actions are logged.  
- **Observability in chat:** Q renders alarm tables/graphs and filtered logs (role-scoped).  
- **Optional dashboard:** CloudFront OAC to private S3 shows a read-only, ops-focused UI concept.  

## Tech Stack  
- **Languages:** HTML  
- **AWS Services:** Amazon Q (Chat Applications), SNS, CloudWatch, EventBridge, Lambda, S3, CloudFront (OAC), IAM  
- **IaC Tool:** AWS CloudFormation  
- **Other Tools:** AWS CLI, Slack  

## Deployment Instructions  
> **Note:** Many commands are identical across shells; the main differences are line continuation (PowerShell: `` ` `` • Bash: `\` • cmd.exe: `^`), environment variables (PowerShell: `$env:NAME=...` • Bash: `NAME=...` • cmd.exe: `set NAME=...`), and path separators.  

> The **CloudWatch alarm**, **SNS topic**, and **Slack channel configuration’s SNS region** must be in the same region (e.g., `us-east-1`).

1. In **Amazon Q Developer in chat applications**, connect your Slack workspace and note your **Workspace ID (T…)** and **Channel ID (C…)**. Invite the app to the channel: `/invite @Amazon Q`.  

### CloudFormation  
2. Clone this repository.  
   
3. Edit the `params.json` file to customize the deployment.  
    - `ConfigurationName` is the friendly name for the Slack channel configuration in **Amazon Q Developer in chat applications** (e.g., `chatops`).  
    - `SlackWorkspaceId` is your Slack **Workspace (Team) ID** beginning with `T…`. You’ll see this after authorizing Slack in the Amazon Q console.  
    - `SlackChannelId` is the **Channel ID** beginning with `C…` for the Slack channel that will receive alerts/commands. In Slack, right-click the channel → Copy link; the last path segment is the ID.  
    - `SnsEmail` is an optional email address to subscribe to the SNS topic for alert copies. If provided, **confirm the subscription** from your inbox.  
    - `CreateTestEC2Instance` - Set to `true` to create a small **SSM-managed** test instance used by the sample CPU alarm. Set to `false` if you already have an instance.  
    - `ExistingInstanceId` - If you have an existing EC2 instance to monitor, put its **instance ID** here (overrides the test instance for the alarm target). Make sure it’s in the **same region** as this stack.  
    - `AlarmCpuThreshold` is the CPUUtilization threshold (%) for the CloudWatch alarm (default `70`). The template evaluates **2 × 60s** periods before alarming.  
    - `CreateFrontend` - Set to `true` to create the optional **CloudFront + OAC + S3** read-only dashboard (private S3 origin). Set to `false` to skip.  
    - `DashboardBucketName` is the optional S3 bucket name for the dashboard. Leave blank to let the template create an **account/region-unique** name.  
    - `VpcId` is the VPC for the optional test EC2 path. If `CreateTestEC2Instance` is true, provide your **default VPC ID** in this Region. The instance will auto-place into a default subnet and use **SSM Session Manager** (no public ingress).  
   
4. Deploy the CloudFormation stack:  
    ```bash
	cd cloudformation
	aws cloudformation deploy \
	--stack-name chatops-ops-excellence \
	--template-file chatops-ops-excellence.yaml \
	--parameter-overrides file://params.json \
	--capabilities CAPABILITY_NAMED_IAM \
	--tags Project=aws-chatops-operational-excellence-pillar
	```

5. *(Optional)* Send a structured test message (CLI → Slack via SNS).  
	
    Create `q-custom.json`:  
	```json
	{
	"version": "1.0",
	"source": "custom",
	"content": {
		"textType": "client-markdown",
		"title": ":white_check_mark: CLI ChatOps Test",
		"description": "Delivered via SNS → Amazon Q → Slack."
	  },
	"metadata": { "eventType": "OpsTest" }
	}
	```
	
	Publish to SNS:  
	```
	aws sns publish \
	--topic-arn "<AlertsTopicArn from stack Outputs>" \
	--message file://q-custom.json \
	--region us-east-1
	```
	
 > **Note**: Ensure the AWS CLI user (`aws configure`) or CloudFormation assumed role has sufficient permissions to manage **S3**, **EC2**, **SNS**, **EventBridge**, **Lambda functions**, **Amazon Q Developer in chat applications**, **CloudWatch Alarms**, **CloudFront**, **Security Groups**, and **IAM resources**.  

## How to Use (Validate Operational Behaviors)  
1. **Deploy the infrastructure** using CloudFormation.  

2. **Trigger a CPU alarm** on the instance. If using the test instance, connect via **SSM Session Manager**. The stress command (Amazon Linux 2) can be used to increase the CPU load. Within ~2-3 minutes, the CloudWatch alarm flips to **ALARM**, publishes to **SNS**, and appears in Slack (and email if subscribed).  
    ```bash
	sudo yum install -y stress
	stress --cpu 2 --timeout 600
	```

3. **Verify/Operate from Slack**  
	```plaintext
	@Amazon Q cloudwatch describe-alarms --state OK --region us-east-1
	@Amazon Q lambda invoke --function-name chatops-RestartMyLambda-<YourStackName> --payload '{}'
	```
	
## Project Structure  
```plaintext
aws-slack-operational-excellence-pillar
├── assets/                              # Images, diagrams, screenshots
│   ├── architecture-diagram.png         # Project architecture diagram
│   ├── dashboard-screenshot.png         # Optional frontend dashboard (read-only concept)
│   └── slack-alert-cpu.png              # Slack notification for high CPU
├── cloudformation/                      # CloudFormation templates
│   ├── chatops-ops-excellence.yaml      # Main CloudFormation template
│   └── params.json                      # Parameter values for CloudFormation
├── src/                                 # Website files
│   └── index.html                       # Default web page
├── LICENSE                              
├── README.md                            
└── .gitignore                           
```  

## Screenshots  
![Dashboard Screenshot](assets/dashboard-screenshot.png)  
*Figure 2: Read-only dashboard concept via CloudFront + OAC → private S3.*  

![Notification Screenshot](assets/slack-alert-cpu.png)  
*Figure 3: High-CPU alarm delivered to Slack (SNS → Q).*  

## Future Enhancements  
- **Runbooks in Slack** - Link markdown runbooks that Amazon Q can surface alongside alerts for faster resolution.  
- **Dashboard actions** - Add API Gateway + Lambda so dashboard buttons can trigger approved remediations.  
- **Additional signals** - Include EC2 status checks, RDS failover, ECS task exits, and WAF blocked counts for broader coverage.  
- **Channel logging** - Enable Amazon Q channel logs to CloudWatch for audit/review of in-chat commands.  
- **Approvals** - Insert a lightweight approval step (e.g., Step Functions) before sensitive operations.  

## License  
This project is licensed under the [MIT License](LICENSE).  

---

## Author  
**Patrick Heese**  
Cloud Administrator | Aspiring Cloud Engineer/Architect  
[LinkedIn Profile](https://www.linkedin.com/in/patrick-heese/) | [GitHub Profile](https://github.com/patrick-heese)  

## Acknowledgments  
This project was inspired by a course from [techwithlucy](https://github.com/techwithlucy).  
The frontend dashboard HTML file was taken directly from the course author's original implementation.  
The architecture diagram included here is my own version, adapted from the original course diagram.  
I designed and developed all Infrastructure as Code (CloudFormation) and project documentation.  
