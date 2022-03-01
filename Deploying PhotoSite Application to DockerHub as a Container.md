**<u>YouTube URL for Deploying PhotoSite Application to DockerHub as a Container -</u>** [https://www.youtube.com/watch?v=D4eWtDDPBPs](https://www.youtube.com/watch?v=D4eWtDDPBPs)

1. Creating, Running and Pushing image - 

docker build -t yd8937/photosite:photositeapp .

docker run yd8937/photosite:photositeapp

docker push yd8937/photosite:photositeapp

[[Assets/Images/3/1.png]]

2. Once it gets pushed into dockerhub->tags then Build and run the image using these commands

docker-compose build

docker-compose run web rails db:create db:migrate

docker-compose up

[[Assets/Images/3/2.png]]

[[Assets/Images/3/3.png]]

3. Open dockerhub in web browser and see PhotoSite repository-> tags tab.

[[Assets/Images/3/4.png]]

4. We can run and open PhotoSite app from docker desktop as well.

[[Assets/Images/3/5.png]]

5. Output for docker running is - 

[[Assets/Images/3/6.png]]

[[Assets/Images/3/7.png]]

[[Assets/Images/3/8.png]]