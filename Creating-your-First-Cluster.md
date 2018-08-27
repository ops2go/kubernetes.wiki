# Creating your first cluster
## Prepare local environment
We're ready to start creating our first cluster! Let's first set up a few environment variables to make this process easier.
```
export NAME=myfirstcluster.example.com
export KOPS_STATE_STORE=s3://prefix-example-com-state-store
```
For a gossip-based cluster, make sure the name ends with k8s.local. For example:
```
export NAME=myfirstcluster.k8s.local
export KOPS_STATE_STORE=s3://prefix-example-com-state-store
```
Note: You don’t have to use environmental variables here. You can always define the values using the –name and –state flags later.

## Create cluster configuration
We will need to note which availability zones are available to us. In this example we will be deploying our cluster to the us-west-2 region.

aws ec2 describe-availability-zones --region us-west-2
Below is a create cluster command. We'll use the most basic example possible, with more verbose examples in high availability. The below command will generate a cluster configuration, but not start building it. Make sure that you have generated SSH key pair before creating the cluster.
```
kops create cluster \
    --zones us-west-2a \
    ${NAME}
```
All instances created by kops will be built within ASG (Auto Scaling Groups), which means each instance will be automatically monitored and rebuilt by AWS if it suffers any failure.

## Customize Cluster Configuration
Now we have a cluster configuration, we can look at every aspect that defines our cluster by editing the description.
```
kops edit cluster ${NAME}
```
This opens your editor (as defined by $EDITOR) and allows you to edit the configuration. The configuration is loaded from the S3 bucket we created earlier, and automatically updated when we save and exit the editor.

We'll leave everything set to the defaults for now, but the rest of the kops documentation covers additional settings and configuration you can enable.

## Build the Cluster
Now we take the final step of actually building the cluster. This'll take a while. Once it finishes you'll have to wait longer while the booted instances finish downloading Kubernetes components and reach a "ready" state.
```
kops update cluster ${NAME} --yes
```
## Use the Cluster
Remember when you installed kubectl earlier? The configuration for your cluster was automatically generated and written to ~/.kube/config for you!

A simple Kubernetes API call can be used to check if the API is online and listening. Let's use kubectl to check the nodes.
```
kubectl get nodes
```
You will see a list of nodes that should match the --zones flag defined earlier. This is a great sign that your Kubernetes cluster is online and working.

Also kops ships with a handy validation tool that can be ran to ensure your cluster is working as expected.
```
kops validate cluster
```
You can look at all the system components with the following command.
```
kubectl -n kube-system get po
```
## Delete the Cluster
Running a Kubernetes cluster within AWS obviously costs money, and so you may want to delete your cluster if you are finished running experiments.

You can preview all of the AWS resources that will be destroyed when the cluster is deleted by issuing the following command.
```
kops delete cluster --name ${NAME}
```
When you are sure you want to delete your cluster, issue the delete command with the --yes flag. Note that this command is very destructive, and will delete your cluster and everything contained within it!
```
kops delete cluster --name ${NAME} --yes
```
What's next?
We've barely scratched the surface of the capabilities of kops in this guide, and we recommend researching other interesting modes to learn more about generating Terraform configurations, or running your cluster in an HA (Highly Available) mode.

The cluster spec docs can help to configure these "other interesting modes". Also be sure to check out how to run a private network topology in AWS.

