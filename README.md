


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




