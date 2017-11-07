# Setting up Shortcut for production on AWS

For ease of production deployment we provide an [Amazon Machine Image](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html) that you can deploy with one click to EC2. There is still manual customization involved, but at least this prevents you from having to set up all the dependencies from scratch.

This guide assumes you are at least passingly familiar with AWS EC2 and Linux generally.

Our AMI is based on Ubuntu 16.04 LTS, and it comes pre-installed with Shortcut as well as all of its opereating system dependencies, including `ffmpeg` and `node-canvas`. The Shortcut application server is also already installed as a `systemd` service so it will restart if the process dies, or if the server reboots.

# Launching the AMI

To launch an EC2 instance with the Shortcut AMI, simply [click this bookmark link](https://us-west-2.console.aws.amazon.com/ec2/v2/home?region=us-west-2#LaunchInstanceWizard:ami=ami-3d9d4945), which will begin the instance creation process for you. You should now see the "Step 2: Choose an Instance Type" prompt&mdash;select a `t2.small` or larger instance.

> __Note__ &mdash; _If you're doing a small beta deployment and would like to stick to the free tier, `t2.micro` is okay, but we highly recommend upgrading to `t2.small` or larger once you're in full production._

Press "Next" until you get to "Configure Security Groups" and configure a new security group with the following rules:

| Type  | Protocol | Port Range  | Source |
| ------------- | ------------- | ------------- | ------------- |
| SSH  | TCP  | 22  | My IP/Custom/Anywhere**  |
| HTTP  | TCP  | 80  | Anywhere  |
| HTTPS  | TCP  | 443  | Anywhere  |
| Custom TCP  | TCP  | 8443  | Anywhere  |
| Custom TCP  | TCP  | 3000  | Anywhere  |

> __**__ _Be smart! Set this to your static work IP(s) that you'll be SSHing from, or use Amazon's "My IP" feature which detects the IP where you're currently sitting. We don't recommend setting this to "Anywhere"!_

Press "Review and Launch". Review the settings (there will be a warning about your instance being open to the public due to the custom TCP ports we opened for authentication, it's okay) and click "Launch".

Select your key pair options in the popup dialog, then click "Launch".

# Assign a static IP

We're going to use Amazon's Elastic IP to assign a static IP to the new instance. In the EC2 console  in the left menu, under "Network & Security", click "Elastic IPs". Press the "Allocate new address" button, then "Allocate". You should see a success message. Close this and then right-click on the new IP. Select your instance you just launched and click "Associate". Now you have a static IP for your server, which will come in handy later when we configure DNS.

If you go to your new IP in a web browser window, you should see this:

![The default, unskinned Shortcut application.](https://github.com/FeelTrainCoop/shortcut/blob/master/doc-assets/aws-guide/first-screen.png)

# Configuring Shortcut

Not so fast though! That's just the static Apache files serving from `/var/www/html`. What we need to do now is get Shortcut up and running for real. First , `ssh` to your EC2 instance (it'll be as user `ubuntu` since that's the default username for an EC2 Ubuntu instance).

First things first: be a good sysadmin and update the OS!

```bash
sudo apt update && sudo apt upgrade -y
```

Then install the Node.js dependencies for the client and server:

```bash
cd shortcut/client/
npm install
cd ../server
npm install
```

Next we'll run a bash script that copies template configuration files (which are checked in to git with placeholder data) to the real production configuration files (which are ignored by git for security). Go back to your root Shortcut directory and run our setup script:

```bash
cd ../
./setup.sh
```

You should see some messages saying that a number of different files were created.

