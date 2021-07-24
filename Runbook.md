These are notes around the author's implementation of this bot. It's a living document meant to be updated as things get learned. The references to the resources in this doc are in the author's AWS account; substitute them accordingly for other accounts.

## Deployment infrastructure

**Quicklinks**

- CodeBuild: https://us-east-2.console.aws.amazon.com/codesuite/codebuild/projects/rhobot?region=us-east-2
- CodeDeploy: https://us-east-2.console.aws.amazon.com/codesuite/codedeploy/applications/rhobot?region=us-east-2
- CodePipeline: https://us-east-2.console.aws.amazon.com/codesuite/codepipeline/pipelines/rhobot/view?region=us-east-2
- ECR registry: https://us-east-2.console.aws.amazon.com/ecr/repositories/rhobot/?region=us-east-2
- Spot: https://us-east-2.console.aws.amazon.com/ec2sp/v1/spot/home?region=us-east-2#
- Instances: https://us-east-2.console.aws.amazon.com/ec2/v2/home?region=us-east-2#Instances:
- Discord application: https://discordapp.com/developers/applications/693789340450553877/bot
- Steam API key: https://steamcommunity.com/dev/apikey
- BattleNet client: https://develop.battle.net/access/clients/9b2314b3a0454bdf93febe921856f6a6
- DynamoDB table: https://af-south-1.console.aws.amazon.com/dynamodb/home?region=af-south-1#tables:selected=rhobot;tab=overview

**Deployment diagram**

![](https://github.com/xpcoffee/rhobot/wiki/assets/rhobot-deployment-diagram.svg)

## Agents on the host

**CodeDeploy** - this is set up by [AWS Systems Manager Distributor](https://us-east-2.console.aws.amazon.com/systems-manager/state-manager/6a43647e-655d-47b7-aa6b-58aa0c762c05/description).

**Docker** - this is set up in the EC2 instance UserData script defined in [this launch template][launch-template].

## Debugging deployment

**You can often find an issue via the CodeDeploy management console:** https://us-east-2.console.aws.amazon.com/codesuite/codedeploy/deployments?region=us-east-2&deployments-meta=eyJmIjp7InRleHQiOiIifSwicyI6e30sIm4iOjUwLCJpIjowfQ

**You can find logs on the instance.** Use InstanceConnect in the EC2 management console to jump onto the instance.
 - **UserData execution logs** can be found on the instance at `/var/log/user-data.log`.
 - **CodeDeploy logs** on the instance can be found at `/var/log/aws/codedeploy-agent/codedeploy-agent.log`

**Deployment fails with all stages skipped.** CodeDeploy agent isn't running on the instance. Setting it up hasn't yet been automated. [You need to install and start it manually.][install-codedeploy-agent]

[install-codedeploy-agent]: https://docs.aws.amazon.com/codedeploy/latest/userguide/codedeploy-agent-operations-install-linux.html

**Deployment fails due to docker missing.** Docker needs to be installed on the instance. This isn't automated yet. [You need to do it manually][setup-docker-ec2].

[setup-docker-ec2]: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/docker-basics.html

**Deployment fails due to insufficient space on host.** This is usually due to docker images taking up too much space. Confirm this with:
```bash
# progressively replace / with the directory that uses the most space to find primary culprits
sudo du / -cBM --max-depth=1 2> >(grep -v 'Permission denied') | sort -na
```
If digging leads to `/var/lib/docker/overlay2/`, prune older images using the following command:
```bash
# may need to be sudo - try without it first
docker system prune -a
```
If you get a bunch of GB back, try the deployment again.

## Creating a new EC2 Spot fleet request

The bot runs on an EC2 instance that is requested using Spot to reduce the running cost. This is done using a Spot instance request. The following describes the configuration of the spot instance request. This is necessary in the event we want to run another bot or update the hardware configuration (Spot requests can't be modified, they have to be recreated).

1. Navigate to the [new spot request](https://us-east-2.console.aws.amazon.com/ec2sp/v2/home?region=us-east-2#/spot/launch) screen.
1. Select the latest version of [this launch template][launch-template]
1. Select to **maintain capacity** at 1 instance.
1. Set stop behaviour to `terminate`
1. Under **Fleet request settings**: ensure the Allocation strategy is set to **lowest price**

## Manually setting up an EC2 instance to host the bot (shouldn't be needed; use automation instead)

Use this guide to create a new EC2 Spot instance request

1. Launch an instance from [this launch template][launch-template].
1. Restart the CodeDeploy deployment. https://us-east-2.console.aws.amazon.com/codesuite/codedeploy/deployments?region=us-east-2&deployments-meta=eyJmIjp7InRleHQiOiIifSwicyI6e30sIm4iOjUwLCJpIjowfQ
1. Ensure the EC2 instance security group allows ingress for InstanceConnect. See also [the EC2 Instance Connect setup guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-connect-set-up.html?icmpid=docs_ec2_console#ec2-instance-connect-setup-security-group).

## EC2 launch template contents

We use the following:

 - Amazon Linux image (`ami-0d8d212151031f51c` at the time of writing)
 - t3.nano instance type (cheapest)
 - an [IAM instance profile][iam-instance-profile-for-codedeploy] that allows CodeDeploy
 - instance tag `key: stack` and `value: rhobot` (this is used to target the instance in CodeDeploy)
 - a userdata script to install and start docker

```bash
#!/bin/bash -xe
exec > >(tee /var/log/user-data.log|logger -s 2>/dev/console) 2>&1

echo "[bootstrap] Refreshing yum"
yum -y update
sudo yum install -y jq

REGION=$(curl -s 169.254.169.254/latest/dynamic/instance-identity/document | jq -r ".region")
echo "[bootstrap] Detected region ${REGION}"

## CodeDeploy agent is set up by AWS SSM Distributor

## Docker Bootstrap ##
echo "[docker] Installing dependencies"
yes | sudo amazon-linux-extras install docker
echo "[docker] Starting docker service"
sudo service docker start
echo "[docker] Adding ec2-user permissions"
sudo usermod -a -G docker ec2-user
echo "[docker] Done"
```

## Lessons learned

**CodeDeploy agent requires the right permissions on the instance.** To do this, [create an IAM instance profile][iam-instance-profile-for-codedeploy] and [set it when you create the SpotFleet][create-spot-fleet].

[iam-instance-profile-for-codedeploy]: https://docs.aws.amazon.com/codedeploy/latest/userguide/getting-started-create-iam-instance-profile.html#getting-started-create-iam-instance-profile-console
[create-spot-fleet]: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-fleet-requests.html#create-spot-fleet

[launch-template]: https://us-east-2.console.aws.amazon.com/ec2/v2/home?region=us-east-2#LaunchTemplateDetails:launchTemplateId=lt-095280f913f4b490c
