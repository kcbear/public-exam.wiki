## Main 3 big tickets

1. Build image from DockerFile
2. Name and Tag images
3. Save image as OCI archives


***

-- Exam scenario ---
https://github.com/nigelpoulton/ckad

### build image from Dockerfiles
docker image build -t ckad:docker . <-- all files in such directory

- to verify

docker ls

### tag/Dockerfile
cd /app

**podman --help**

podman **image build -t** ckad:pluralsight **-f** /configs/Dockerfile .

- to verify

podman image ls

### image push to repo
podman image ls

podman image **tag** ckad:pluralsight **docker.io/myrepo/ckad:pluralsight**

- to verify

podman image ls


### archiving image to oci-archive
podman save --help

podman **save** **--format** oci-archive -o ckad.tar ckad:pluralsight

- to verify

ls ckad.tar



***


### jobs and cronjobs

- K8s api
- jobs/run pods to *completion*/managed by a **controller**
- restarts/retires/kill it/TTL
- a question may appear as having a pod but it may ask for a JOB actually!

Yaml explain:

- container (app) - hold and run app code
- pod template - run on K8s / start container
- job template - running the pod 
- cronjob - creating the job against schedule / watch the clock

![image](https://github.com/user-attachments/assets/b39ea86d-f69a-4ddd-8e95-928951039288)

### Jobs

- kubectl apply -f job1.yml / to create job according to yaml
- kubectl get jobs --watch
- kubectl get pods --watch
- restartPolicy: Never <-- good for troubleshooting as last pod stays

### Cronjobs

- Timezone comes from K8s API server
- cronjobs check every 10 sec for new tasks
- 100+ any job missed then cronjob controller wont try more / startingDeadLineSeconds means job to start within this period and job may be missed if a low value such as 10 sec as cronjob controller runs every 10 sec 
- concurrencyPolicy

-- Exam scenario ---

Q1 job to cronjob
- kind: Job -> kind CronJob / turning a job into cronjob
- job spec can be embedded/reuse, adding **schedule:** "*/2 * * * *" <-- every 2 min 
- to verify: kubectl get cronjobs

Q2 cronjob occasionally start failed
- startingDeadlineSeconds <-- less than 10sec value leads to job missing
- increase to 10 seconds

Q3 troubleshooting, access logs of failed pods, job in **SOME** namespace
- kubectl config set-context --current --namespace=pluralsight  <-- Will make all commands against the same namespace
- restartPolicy: OnFailure <-- update it to **Never**
- to verify / kubectl describe job ckad1


***

Multi-container pods

- why multiple containers? integrated env while every container does 1 thing only/separation of concerns
- Main app/ sidecar
- **Ambassador Pattern** : sidecar/ambassador container runs alongside the app container for as long as the pod runs

![image](https://github.com/user-attachments/assets/91951a6c-d05c-498f-85f2-18e4c364163b)
- database env can vary and instead of code in the Main app, information or knowledge is hosted in ambassador container. communication via localhost/intercept / proxying the DB connection

- **Adapter Pattern** : keep original format in outputs of Main app, Adapter convert to target format and output

![image](https://github.com/user-attachments/assets/7abbbbc5-c836-436e-8be9-286ab63c318b)

- init container: governs running sequence of container, startup depends on another container status

![image](https://github.com/user-attachments/assets/0f7956e0-7a61-499d-9261-8d7d9c0508be)
![image](https://github.com/user-attachments/assets/cb61fbf0-df44-4d9c-ac86-1877aa420ac4)


### Persistent and Ephemeral Volumes

* PersistentVolumes, PersistentVolumeClaims, and StorageClasses

![image](https://github.com/user-attachments/assets/aa95758e-8b83-4d06-b603-96142b3afa60)

The whole point of volumes in Kubernetes is to decouple application data from the actual application itself and the containers the application runs in.

Cloud clusters can only use cloud storage. Anyway, I guess for on‑prem it could be NetApp or EMC or whatever. Then, if you're in the cloud, maybe on AWS, it might be Elastic Block Store, or if you're in Azure, it might be Azure file

The thing that glues the storage to the cluster is a driver or a plugin. So, whatever the **external storage** happens to be here, in order for it to be used on **Kubernetes, you've got to install the right driver or plugin on your cluster**

normal pattern is to use a **StorageClass** to define a class of storage with all of the **features** that you want from the **back‑end system**. Then, when you deploy your **Pods**, you reference a **PersistentVolumeClaim** that makes a reference to the **class**. And when the is **Pod scheduled**, **storage** on the back end here gets dynamically **provisioned and attached** to the **Pod**

### storage class

storage plugins run as system pods managed by a **daemon set (thus run on every node)**


actually want a class that doesn't provision the volume until a pod tries to mount it. Which if you haven't used it before, is a nice little feature that avoids the potential of a volume being created before a pod, and then when the pod actually does get created and scheduled, it gets scheduled to a node that doesn't have access to that volume. Which actually does happen in environments where a single cluster spans multiple zones or regions, but the storage doesn't.

**volumeBindingMode: WaitForFirstConsumer**. Basically, even if a PVC is created, don't create the actual volume until a pod claims it.

![image](https://github.com/user-attachments/assets/2f2686d0-875c-4477-9ae9-53e1df8bbfab)

![image](https://github.com/user-attachments/assets/d8ff25ca-6fff-4d01-9e00-c207d7c4411c)

![image](https://github.com/user-attachments/assets/130e68e9-567d-45e8-9654-1debdd6f8ac8)


App failing to start, "pending":

- set namespace
**kubectl config set-context --current --namespace=backend**

check deployment.yaml, then locate **containers**, **volumes**, **PVC** names

- check PVC exists 
**kubectl get pvc**

- use describe to get fail reasons, maybe a PVC with wrong name!
**kubectl describe pod <pod name>**

- after deployment.yaml correction

**kubectl delete -f deployment.yaml**

**kubectl apply -f deployment.yaml**

-------

share emptyDir ephemeral volume
![image](https://github.com/user-attachments/assets/872824d4-470f-47e9-a287-a71bf35e0298)


### RECAP!

- perform basic tasks with **OCI container images** using the tools that will be available to you in your exam environment. We looked at **Builder, Docker, and Podman**
- **pod runs through to successful completion**. And at first glance, it might sound like that's a pod question, but really, they're asking you to **wrap a pod in a job**.
- **certain times or at certain intervals**, they're talking about **CronJobs**
- multi‑container pods, **initContainers and sidecars**
- pod can have multiple **initContainers**,  execute in the order that you list them. Oh, and **in series**
- **sidecar**,  regular containers under the normal container block in the pod template, implementing **separation** of concerns
![image](https://github.com/user-attachments/assets/1e870b94-d4af-4274-a1bc-83d4f6f30101)

- **persistent and ephemeral volumes.** These are about **separating** the lifecycle of application **data** from the **application** itself.

- **PersistentVolumeClaims and StorageClasses, as well as Ephemeral Volumes** for use cases like caching and other temporary data stores
