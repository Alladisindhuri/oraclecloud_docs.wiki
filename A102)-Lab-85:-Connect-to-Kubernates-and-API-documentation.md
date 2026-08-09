Note refer from 12:08 on 24/0726 for automation Google gemini
Connect to Kubernates:
1. Create a Kubernates cluster

<img width="1607" height="838" alt="image" src="https://github.com/user-attachments/assets/831df3da-9321-4f18-860a-e44a2d5dbafa" />

2. Click on cluster. click on Actions -> Access Cluster.

<img width="1596" height="832" alt="image" src="https://github.com/user-attachments/assets/739b1395-3db4-4247-adfc-93dbf7f71abc" />

3. Accessomg the Cluster:

1. Local Access

This option is for working from your own laptop or desktop using a local terminal (PowerShell, Command Prompt, Terminal, etc.).

Before you can use it, you typically need to:

Install the OCI CLI. Install kubectl. Configure OCI CLI authentication (API signing keys). Generate the kubeconfig file locally.

This option is intended for developers who want to manage the cluster from their own machine.
<img width="1575" height="796" alt="image" src="https://github.com/user-attachments/assets/e3a03da4-e189-4f64-8760-6024b8c6d56f" />

2. Clpud Shell Access:

<img width="1597" height="802" alt="image" src="https://github.com/user-attachments/assets/fbc80f20-5a69-4ccf-8ff0-8ec44e3db055" />

3. Open the CLoud Shell

<img width="1917" height="565" alt="image" src="https://github.com/user-attachments/assets/93427a7e-8b70-4d97-8082-3dc6ca0f1ca0" />

<img width="1911" height="718" alt="image" src="https://github.com/user-attachments/assets/253a4e0a-b0bd-4ae0-83bc-f466b38bf029" />

<img width="1917" height="587" alt="image" src="https://github.com/user-attachments/assets/cb695eee-54c9-490f-b03b-a4ead938a072" />

4. Enter cat command to see the cluster configuration

cat cluster path
```
cat /home/alladiguru/.kube/config
```

<img width="1876" height="782" alt="image" src="https://github.com/user-attachments/assets/a8d552e3-e2bc-492a-a6b0-ffd20018da67" />

5. To check the version of Kubernetes cluster

```
kubectl version
```
<img width="1869" height="981" alt="image" src="https://github.com/user-attachments/assets/db569f31-d317-43f0-94ae-13e424f8311b" />

The kubectl version command displays the version information for both the kubectl client (installed on your machine or Cloud Shell) and the Kubernetes server (your OKE cluster).

Kubernetes recomend version difference to be +/- 1

6. kubectl cluster-info

The kubectl cluster-info command displays information about the Kubernetes cluster that kubectl is currently connected to.

```
kubectl cluster-info
```
<img width="1531" height="800" alt="image" src="https://github.com/user-attachments/assets/59ec5f56-cda8-4370-b98c-3e8558c49089" />
<img width="1585" height="807" alt="image" src="https://github.com/user-attachments/assets/97cb1c04-4d33-4ded-a2b9-870d0f4457a6" />

Check if we are accessing the correct cluster.
kubectl Cluster-info shows kubernetes API public end point and DNS

Kubernetes control plane

The control plane is the "brain" of the Kubernetes cluster.

It manages:

* Scheduling pods

* Monitoring cluster health

* Deploying applications

* Managing nodes

* Port 6443 is the default secure port for the Kubernetes API Server.

CoreDNS

CoreDNS is the DNS service inside Kubernetes.

It allows applications to communicate using service names instead of IP addresses.

7. kubectl api-resources

The kubectl api-resources command lists all Kubernetes resource types that are available in the cluster.

Kubernetes manages everything as an API resource. This command asks the API server:

"What types of resources can I create and manage in this cluster?"

It then displays a table of all supported resource types.

```
kubectl api-resources
```
<img width="1447" height="806" alt="image" src="https://github.com/user-attachments/assets/34551d2b-5f0a-4ede-a4ef-50486303d5de" />

Understanding kubernetes terminology/ API in kubernetes:

* The below are like IAM polices, these are level of access in cluster. Role based access control


```
clusterrolebindings                              rbac.authorization.k8s.io/v1      false        ClusterRoleBinding
clusterroles                                     rbac.authorization.k8s.io/v1      false        ClusterRole
rolebindings                                     rbac.authorization.k8s.io/v1      true         RoleBinding
roles                                            rbac.authorization.k8s.io/v1      true         Role
```
* We need a PodDisruptionBudget (PDB) whenever we want to protect application availability during voluntary disruptions such as node drains, cluster upgrades, or autoscaler scale-downs. Without a PDB, Kubernetes may evict too many pods at once, causing downtime.

```
poddisruptionbudgets                pdb          policy/v1                         true         PodDisruptionBudget
```
* This certificate needed to access cluster

```
certificatesigningrequests          csr          certificates.k8s.io/v1            false        CertificateSigningRequest
```

* whenever some software is running on top of our operating system is called daemon. In Kubernetes everything runs as service, to run that service it needs daemon.

```
daemonsets                          ds           apps/v1                           true         DaemonSet

``` 
* In Kubernetes, application is called deployment.

```
deployments                         deploy       apps/v1                           true         Deployment

```
* A ReplicaSet in Kubernetes is a controller that ensures a specified number of identical pods are always running. If a pod crashes or a node goes down, the ReplicaSet automatically creates a new pod to maintain the desired count.
```
replicasets                         rs           apps/v1                           true         ReplicaSet
```
* To set the resource limit of utilization for pods
```
resourcequotas                      quota        v1                                true         ResourceQuota
```
* Persistentvolume is a similar concept to block volume
```
persistentvolumes                   pv           v1                                false        PersistentVolume
```
* it is used to store credentials of app team
```
secrets                                          v1                                true         Secret
```
* if one resource wants to connect to another resource in other application, they use it as service account

```
serviceaccounts                     sa           v1                                true         ServiceAccount
```
* To logically segregate the applications or services.

```
namespaces                          ns           v1                                false        Namespace
```
namespaces                          ns           v1                                false        Namespace
```

8. To check the API- version

```
kubectl api-versions
```

<img width="1555" height="797" alt="image" src="https://github.com/user-attachments/assets/9a1f962f-ec90-4585-b8fa-8dc0d7465886" />

9. Get Pods:

```
kubectl get pods
```

<img width="1817" height="790" alt="image" src="https://github.com/user-attachments/assets/4766694e-e0f2-4159-9f6f-ed20ef6a24bb" />

By above command we can there is only one "default" namespace and there are no pods running in it.

10. Create new namespace

```
kubectl create namespace app
```

<img width="1901" height="802" alt="image" src="https://github.com/user-attachments/assets/920eb5cb-6737-4f2d-8ac6-e745094d3c2e" />

11. To check the pods in new namespace

```
kubectl get pods -n [namespace_name]
```

<img width="1148" height="692" alt="image" src="https://github.com/user-attachments/assets/104055af-5dfb-445d-94b1-d9cb9a6b2b4e" />

12. To create an application
```
kubectl create deployment app-deploy --image=nginx:latest --replicas=2 -n app
``` 

<img width="1911" height="531" alt="image" src="https://github.com/user-attachments/assets/13e0923b-2240-47a8-95a7-5ec97f0ed170" />

13. Now we have created application, check if two pods are running
<img width="1906" height="655" alt="image" src="https://github.com/user-attachments/assets/1a275ccf-88e6-43c6-9281-d3c6e3556be7" />

```
kubectl get pods -n app
```

<img width="1555" height="797" alt="image" src="https://github.com/user-attachments/assets/9a1f962f-ec90-4585-b8fa-8dc0d7465886" />

