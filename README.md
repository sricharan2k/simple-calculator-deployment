


Create a Folder and Your HTML File

Create a working directory and put your index.html inside 



Create the Dockerfile

Inside the same ~/docker-html-demo folder, create the Dockerfile so Docker knows how to package your HTML file 

Build Your Docker Image

Build the image locally on CentOS. Replace <your-dockerhub-username> with your actual Docker Hub ID:
bash
docker build -t <your-dockerhub-username>/my-html-app:v1 .
Use code with caution.
Push the Image to Your Docker Hub Portal

If you want the image saved in your Docker Huaccount so you can pull or copy it anywhere later:
1. Log in to Docker Hub from your CentOS terminal (enter your username and password/access token when prompted):
bash
docker login
Use code with caution.

2. Push your built image to Docker Hub:
bash
docker push <your-dockerhub-username>/my-html-app:v1
Use code with caution.
(You can now log into docker.com in your browser and see my-html-app listed in your repositories, along with the docker pull command to copy).

Deploy (Run) the Container on CentOS

Start the container from your image and open the firewall port:
bash
docker run -d --name my-web-app -p 8080:80 <your-dockerhub-username>/my-html-app:v1

sudo firewall-cmd --add-port=8080/tcp --permanent
sudo firewall-cmd --reload
Use code with caution.
Verify it is running:
bash
curl http://localhost:8080

DEPLOYMENT OF APP in kubernetes 

After packaging the application into a Docker image and pushing it to a container registry, Kubernetes is used to orchestrate, scale, and expose the application. Instead of manually managing containers on a single host, Kubernetes uses declarative YAML manifests to maintain the desired state of the application across a cluster.

---

### Core Concepts Used in This Deployment

1. **Pod**
   * The smallest deployable compute unit in Kubernetes.
   * Wraps the running Docker container and provides it with a unique cluster IP address and shared storage/network resources.

2. **Deployment (`deploy.yaml`)**
   * Manages stateless applications by defining the desired state (such as the Docker image version and number of pod replicas).
   * Uses a **ReplicaSet** behind the scenes to ensure the specified number of pods are always running. If a pod crashes or a node goes down, the Deployment automatically creates a replacement pod.
   * Supports zero-downtime rolling updates and rollbacks when a new Docker image is released.

3. **Service (`service.yaml`)**
   * Because pods are temporary and their IP addresses change whenever they restart, a Service provides a permanent, stable network endpoint to access them.
   * Uses **label selectors** to route incoming traffic to the matching pods.
   * **NodePort** exposes the application on a static port across every worker node's IP address, allowing external users to open the website in a browser.

---

### Step 1: Create `deploy.yaml`
Create a Deployment manifest file (`deploy.yaml`) in the project directory. This file instructs Kubernetes which Docker image to pull from the container registry, which container port to open, and how many pod replicas to run.

### Step 2: Create `service.yaml`
Create a Service manifest file (`service.yaml`) in the project directory. This file defines a `NodePort` service with label selectors to route external network traffic to the running pods.

### Step 3: Apply the Manifests to the Cluster
Submit the YAML files to the Kubernetes API server using `kubectl apply`. Kubernetes compares the desired state defined in these files against the current cluster state, schedules the pods onto worker nodes, and configures the network routing:

```bash
kubectl apply -f deploy.yaml
kubectl apply -f service.yaml
```

### Step 4: Verify Resources and Access the Website
Confirm that the ReplicaSet has spun up the pods and the Service is listening on the assigned port:

```bash
kubectl get pods
kubectl get deployments
kubectl get svc
```

Once the pods are in the `Running` state, open your browser and access the application using any cluster node's IP address and the assigned `NodePort`:
```text
http://<Node-IP>:<NodePort>
```




