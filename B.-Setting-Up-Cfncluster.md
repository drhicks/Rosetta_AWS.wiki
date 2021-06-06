+ Cfncluster is another way to spin up computation clusters but it comes with some caveats:
  + It spins up clusters only in a single Availability Zone
  + It takes a lot of time to scale instances up to the desired number of instances.

+ If you want to run a relatively small cluster (~80-100 EC2s), then cfncluster might be easier for you to set up and run. But if you want to do this on a constant basis, AWS Batch is recommended.

+ Follow Steps 1 through 3 as in the wiki except that in the VPC creation, create one Private subnet instead of five in any of the Availability Zone you wish.

+ To create a new AMI, follow the steps listed in cfncluster manual [here](http://cfncluster.readthedocs.io/en/latest/ami_customization.html). Ensure that you launch your EC2 instance in the Public subnet or else you will not be able to SSH into it.

+ If you haven't figured out how to create a new AMI from the stopped instance, just right click on the instance that you stopped, go to **Images** and click on **Create Image**. Enter an Image Name and Image Description and press **Create Image**. Your AMI should start getting created now. Here is a screenshot of it:

[[images/11. Setting_Up_Cfncluster/creating_image.png]]

+ Take note of the ID of the Custom AMI that you created. This can be done by clicking on **AMIs** under **Images** on the left panel. This will list all the AMIs that you have created. Search for the ID of the AMI you created.

+ Now start your stopped instance and install awscli and pip using `sudo apt install awscli python-pip`. Next install cfncluster with `sudo pip install cfncluster`. If you are getting locale errors, add `LC_ALL="en_US.UTF-8"` to /etc/default/locale and restart your instance. Then again try install cfncluster using the command mentioned before.

+ Now configure awscli using the instructions in step 2 in 6. Building Rosetta.

+ Next enter `cfncluster configure`, then press `Ctrl-z`.

+ Now enter `ls -a`. You will see a folder named **.cfncluster**. Go into that folder with the command `cd .cfncluster`.

+ Download the cfncluster template file from the **Cfncluster** folder in the repository and modify it according to your needs by following the instructions from cfncluster [docs](http://cfncluster.readthedocs.io/en/latest/configuration.html#configuration-options). This will be your cfncluster config.

+ Now in the .cfncluster folder create a new config file with `vi config`, press `i` to get into insertion mode, then copy paste your modified cfncluster config file that you created in the previous step into it. The press `Shift + zz` to save and exit.

+ You now have your cfncluster configured. Now you just have to spin up the cluster with the command `cfncluster create YOUR_CLUSTER_NAME`. If you are getting errors, then try adding Administrative rights to your IAM profile.

+ After the creation is done, you will get the IP addresses of the Master node returned to you. Login to the master and then submit jobs using the instructions [here](http://cfncluster.readthedocs.io/en/latest/hello_world.html).