# Interview-Questions-2

*********************************************************************************************
 Production Issues & Troubleshooting – Interview Answers (Azure DevOps / DevOps Engineer)
 ********************************************************************************************

1. If production fails during on-call shift, how do you troubleshoot and fix it?
If a production issue occurs during my on-call shift, my first priority is to understand the impact and restore service as quickly as possible.

First, I check alerts and monitoring dashboards to see what exactly failed — whether it’s application, infrastructure, database, or deployment related.

Then I follow a structured troubleshooting approach:
• Check recent deployments in Azure DevOps to see if a new release caused the issue.
• Look at application logs and system logs to identify error messages.
• Verify infrastructure health such as CPU, memory, or pod status if the application runs on Kubernetes.
• Check database connectivity and response times.

If the issue is caused by the latest release, I immediately trigger a rollback to the previous stable version.

Once the service is restored, I perform root cause analysis and document the incident to prevent similar issues in the future.

2. If a Kubernetes pod is continuously restarting, how do you troubleshoot it?
If a pod in Kubernetes keeps restarting, I usually suspect a CrashLoopBackOff or configuration issue.

My troubleshooting steps are:
• First check pod status using: kubectl get pods
• Describe the pod to check events: kubectl describe pod <pod-name>
• Check container logs: kubectl logs <pod-name>

This helps identify if the issue is due to:
• Application crash
• Missing environment variables
• Database connection failure
• Resource limits exceeded

If resource limits are the problem, I verify CPU and memory limits in the deployment YAML.

If the issue is configuration-related, I check ConfigMaps, Secrets, and environment variables.

Once the root cause is identified, I update the configuration or redeploy the application.

3. If production fails during a CI/CD pipeline deployment, what steps do you take?
If production fails during a deployment from the Azure DevOps pipeline, I immediately pause further deployments and start troubleshooting.

First I check the pipeline logs to see which stage failed — build, test, or deployment.

Then I verify:
• Deployment scripts
• Environment variables
• Service connections
• Infrastructure availability

If the issue happened after deployment and the application is unstable, I roll back to the previous stable release.

If the pipeline failure is due to configuration issues like incorrect environment variables or secrets, I fix the configuration and redeploy.

Finally, I ensure proper validation checks are added to the pipeline so the same issue doesn't happen again.

4. If SQL queries are taking a long time in production, how do you troubleshoot and optimize them?
When queries in SQL Server start taking longer than expected, I first try to identify which queries are slow.

I check:
• Query execution plans
• Query statistics
• Database CPU and memory usage

Then I analyze the problematic queries to see if there are issues like:
• Missing indexes
• Full table scans
• Large joins
• Poor query design

Common optimizations include:
• Adding proper indexes
• Optimizing joins and filters
• Avoiding unnecessary SELECT * statements
• Breaking large queries into smaller ones

After optimization, I test performance again and monitor the database to confirm improvement.

5. How do you ensure minimal customer impact during planned maintenance?
During planned maintenance, the goal is to avoid or minimize downtime for users.

First, I schedule maintenance during low-traffic hours.

Then I notify stakeholders and users in advance.

Technically, I use strategies such as:
• Rolling deployments in Kubernetes
• Blue-green deployments
• Load balancer traffic switching

These approaches allow the new version to be deployed while the old version continues serving users.

If something goes wrong, we can quickly switch traffic back to the previous version.

6. How do you perform application performance troubleshooting for Python applications connected to SQL Server?
When troubleshooting performance issues in a Python application connected to SQL Server, I analyze both the application layer and the database layer.

First I check application logs and monitoring tools to identify slow API calls or long response times.

Then I verify:
• Database connection latency
• Query execution times
• CPU and memory usage of the application server or container

If the issue is query-related, I analyze and optimize the SQL queries.

I also check if the application uses connection pooling because inefficient connection handling can slow down performance.

Finally, I may use profiling tools to identify bottlenecks in the Python code.

7. If the database is responding slowly, how do you identify which queries are causing the issue?
If the database is slow in SQL Server, my first step is to identify queries consuming the most resources.

I typically check:
• SQL Server Activity Monitor
• Dynamic Management Views (DMVs)
• Slow query logs

These help identify queries with:
• High CPU usage
• Long execution time
• Large number of reads

Once I find problematic queries, I review their execution plans to understand the bottleneck.

Based on that analysis, I optimize the query, add indexes if necessary, and test performance improvements.


*******************************************************************************************
Kubernetes Interview Answers (DevOps Engineer)
*******************************************************************************************
8. What is a StatefulSet in Kubernetes?
A StatefulSet in Kubernetes is used to manage stateful applications that require stable network identities and persistent storage.

Unlike Deployments, StatefulSets ensure that each pod has a unique identity and stable hostname. They are typically used for applications like databases where data persistence and ordering of pods are important.

Key characteristics:
• Each pod has a stable network identity.
• Pods are created and deleted in order.
• Each pod can have its own persistent storage.

Examples of applications using StatefulSets include databases like MySQL, PostgreSQL, or MongoDB where maintaining state is important.

9. How do you add a 1GB persistent volume for a Kubernetes application?
To add a 1GB persistent volume for a Kubernetes application, we first create a Persistent Volume (PV) and then create a Persistent Volume Claim (PVC) requesting 1GB storage.

Example PVC configuration:

apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi

After creating the PVC, we mount it in the pod or deployment YAML so the application can use the storage.

10. What is a Persistent Volume (PV) and Persistent Volume Claim (PVC)?
A Persistent Volume (PV) is a piece of storage in the Kubernetes cluster that has been provisioned by an administrator or dynamically created using a StorageClass.

A Persistent Volume Claim (PVC) is a request for storage made by a user or application.

The PVC requests storage with specific size and access mode, and Kubernetes binds the claim to an available PV.

In simple terms:
• PV represents the actual storage resource.
• PVC is the request made by the application to use that storage.

11. What is a StorageClass and why is it used?
A StorageClass in Kubernetes defines different types of storage that can be dynamically provisioned.

It allows administrators to define storage parameters such as:
• Provisioner type
• Performance tier
• Replication policy

When a PVC requests storage, Kubernetes automatically provisions a Persistent Volume based on the StorageClass.

This helps automate storage provisioning instead of manually creating volumes every time.

12. How do you create a PVC without a StorageClass?
To create a PVC without a StorageClass, we manually create a Persistent Volume first and then bind a PVC to that volume.

Steps:
1. Create a Persistent Volume with defined storage capacity.
2. Create a Persistent Volume Claim that matches the storage requirements.

The PVC will then bind to the manually created PV instead of using dynamic provisioning through a StorageClass.

13. What are Container Insights in AKS?
Container Insights is a monitoring feature used in Azure Kubernetes Service (AKS) to collect and analyze metrics and logs from containers and clusters.

It provides visibility into:
• Node performance
• Pod health
• CPU and memory usage
• Container logs

Container Insights integrates with Azure Monitor and helps DevOps teams quickly identify performance issues and troubleshoot applications running in AKS clusters.

14. How do you configure containers inside Azure Kubernetes Service (AKS)?
Containers in AKS are configured using Kubernetes manifest files such as Deployment YAML files.

These configuration files define:
• Container image
• Resource limits
• Environment variables
• Ports
• Volume mounts

Example configurations include defining CPU and memory limits, setting environment variables, and mounting persistent volumes.

After defining the configuration in YAML, we deploy it using kubectl commands such as:

kubectl apply -f deployment.yaml

15. If a pod keeps restarting, how do you identify the root cause?
If a pod keeps restarting in Kubernetes, the first step is to check the pod status and logs.

Steps I usually follow:
• Check pod status using: kubectl get pods
• Describe the pod: kubectl describe pod <pod-name>
• Check container logs: kubectl logs <pod-name>

These commands help identify common issues such as:
• Application crashes
• Configuration errors
• Missing environment variables
• Resource limits exceeded

Once the root cause is identified, I update the configuration or fix the application issue and redeploy the pod.


************************************************************************************************************
Azure Monitoring & Observability – Interview Answers (DevOps Engineer)
************************************************************************************************************

16. What activities have you performed using Azure Monitor?
In my experience, I have used Azure Monitor for several operational and monitoring activities.

Some of the key activities include:
• Monitoring application and infrastructure performance.
• Creating alerts for CPU, memory, disk, and service availability.
• Collecting and analyzing logs from virtual machines, applications, and Kubernetes clusters.
• Setting up dashboards to visualize metrics and system health.
• Integrating Azure Monitor with Log Analytics to troubleshoot production issues.
• Monitoring Kubernetes clusters and container workloads.

Overall, Azure Monitor helps provide complete visibility into the health and performance of applications and infrastructure running in Azure.

17. What are the components of Azure Monitor?
Azure Monitor consists of several components that work together to collect, analyze, and act on telemetry data.

The main components include:
• Metrics – Numerical data that describes the performance of resources such as CPU usage, memory, and network traffic.
• Logs – Detailed records collected from applications, systems, and Azure services.
• Log Analytics – A tool used to query and analyze logs.
• Alerts – Notifications triggered when certain thresholds or conditions are met.
• Dashboards and Workbooks – Visualization tools used to monitor system health.

These components together help teams monitor systems and quickly identify issues.

18. What is Log Analytics Workspace?
A Log Analytics Workspace is a centralized environment in Azure where log data from different resources is collected and analyzed.

It stores telemetry data from various sources such as:
• Virtual Machines
• Azure Kubernetes Service clusters
• Applications
• Azure services

Using Log Analytics, we can run queries using Kusto Query Language (KQL) to analyze logs, troubleshoot issues, and generate insights.

It plays a key role in monitoring, troubleshooting, and performance analysis.

19. How would you design Log Analytics Workspace for a multi-client SaaS platform?
For a multi-client SaaS platform, designing Log Analytics properly is important for scalability, security, and cost optimization.

Typically, I follow these best practices:

• Use separate resource groups or workspaces for different environments such as development, staging, and production.
• For multiple clients, we can either use a shared workspace with proper tagging or separate workspaces depending on isolation requirements.
• Implement role-based access control (RBAC) to ensure each team or client only accesses relevant logs.
• Use retention policies to control storage costs.
• Use structured logging and proper naming conventions to easily identify client-specific logs.

This approach ensures better monitoring, security, and efficient troubleshooting across multiple clients.

20. What is the difference between Metrics Alerts and Log Alerts?
Metrics Alerts and Log Alerts are both used to notify teams when something abnormal happens, but they work differently.

Metrics Alerts:
• Based on numerical metric values such as CPU usage or memory usage.
• Triggered when a metric crosses a defined threshold.
• Faster and near real-time monitoring.

Log Alerts:
• Based on log queries executed against data in Log Analytics.
• Use Kusto Query Language to analyze log data.
• Used for more complex conditions and event-based monitoring.

In simple terms, metrics alerts monitor numeric performance indicators, while log alerts analyze log data to detect specific patterns or issues.

21. How do you monitor Kubernetes clusters using Azure Monitor?
Kubernetes clusters can be monitored using Azure Monitor by enabling Container Insights.

Container Insights collects telemetry data from Azure Kubernetes Service clusters and provides visibility into cluster health and performance.

It allows monitoring of:
• Node performance
• Pod status and health
• CPU and memory utilization
• Container logs and events

The collected data is stored in Log Analytics Workspace, where we can run queries and create alerts.

Using dashboards and alerts, DevOps teams can quickly detect issues such as failing pods, resource bottlenecks, or abnormal container behavior.


************************************************************************************************************
Networking & Traffic Debugging – Interview Answers
************************************************************************************************************

22. How do you identify if network traffic is being blocked?
In troubleshooting, I usually follow a layered approach.
First, I check basic connectivity using tools like ping or curl to see whether the destination is reachable.

If the connection fails, I check whether the port is open using tools like:
telnet <IP> <port>
nc -zv <IP> <port>
curl for HTTP/HTTPS endpoints

If the port is not reachable, I verify network security configurations, such as:
Azure Network Security Groups (NSGs)
Firewall rules
Application Security Groups
Load Balancer rules
Kubernetes Network Policies (if the application is running in AKS)

In Azure specifically, I also use:
Network Watcher → IP Flow Verify to see whether traffic is allowed or denied.
NSG Flow Logs to analyze traffic patterns.

So overall, I start from connectivity testing → port verification → security rules → Azure network diagnostics to identify whether traffic is being blocked.

23. How do you trace network connectivity issues using traceroute?
traceroute is mainly used to identify the path packets take from source to destination and detect where the connection is failing.

When I run:
traceroute <destination IP or domain>

It shows the list of intermediate network hops (routers) between my system and the target.

During troubleshooting I check:
Where the packet stops responding
Which hop has high latency

If there are timeouts ( * )

For example:
If traceroute stops at a corporate firewall, it may indicate firewall blocking.
If it stops before reaching the destination subnet, it could be a routing issue or NSG rule.

In cloud environments like Azure, traceroute helps confirm whether traffic is reaching the correct VNet, gateway, or load balancer.

So I use traceroute to pinpoint the network segment where connectivity breaks.


24. How do you identify which component is blocking network traffic?
To identify the exact component blocking traffic, I isolate each layer of the network.

1. Verify Application Layer
First, I check if the application itself is listening on the required port using:
netstat -tulnp
or
ss -tulnp

If the service isn't running, then the issue is application-related rather than network-related.

2. Check OS Firewall
Then I check host-level firewalls such as:
iptables
ufw
firewalld

Example:
sudo iptables -L

This helps confirm if the VM itself is blocking traffic.

3. Check Cloud Network Security
In Azure I verify:
Network Security Group (NSG) rules
Subnet-level NSG
NIC-level NSG
Azure Firewall
Application Gateway / Load Balancer rules

I also use Azure Network Watcher tools like:
IP Flow Verify
Connection Troubleshoot

These tools show whether traffic is Allowed or Denied and by which rule.

4. Check Routing
Sometimes the issue is routing rather than blocking.
So I verify:
Route tables
User Defined Routes (UDR)
VNet peering configuration



Final Summary (Interview Style)

When identifying which component is blocking network traffic, I follow a step-by-step isolation approach. I first verify the application is listening on the required port, then check host firewall rules, followed by cloud network controls like NSGs, firewalls, and load balancer rules. In Azure environments, I also use Network Watcher tools like IP Flow Verify and Connection Troubleshoot to quickly identify which rule or component is denying the traffic.





