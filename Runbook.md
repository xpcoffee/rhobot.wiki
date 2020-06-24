These are notes around the author's implementation of this bot. It's a living document meant to be updated as things get learned.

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

## Debugging deployment

**CodeDeploy logs** on the instance can be found at `/var/log/aws/codedeploy-agent/codedeploy-agent.log`


**Deployment fails with all stages skipped.** CodeDeploy agent isn't running on the instance. Setting it up hasn't yet been automated. [You need to install and start it manually.][install-codedeploy-agent]

[install-codedeploy-agent]: https://docs.aws.amazon.com/codedeploy/latest/userguide/codedeploy-agent-operations-install-linux.html

**Deployment fails due to docker missing.** Docker needs to be installed on the instance. This isn't automated yet. [You need to do it manually][setup-docker-ec2].

[setup-docker-ec2]: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/docker-basics.html

## Lessons learned

**CodeDeploy agent requires the right permissions on the instance.** To do this, [create an IAM instance profile][iam-instance-profile-for-codedeploy] and [set it when you create the SpotFleet][create-spot-fleet].

[iam-instance-profile-for-codedeploy]: https://docs.aws.amazon.com/codedeploy/latest/userguide/getting-started-create-iam-instance-profile.html#getting-started-create-iam-instance-profile-console
[create-spot-fleet]: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-fleet-requests.html#create-spot-fleet
