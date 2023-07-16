# Installation Page

## Docker Installation
1. Install Docker Desktop:     
> https://www.docker.com/products/docker-desktop/

2. Getting Project.  
2.1 Getting source code. 
     
    > 2.1.1 Cloning project 
            
       git clone https://github.com/HuskyIsHere/innvestigate-application.git    

    > 2.1.2 Download zip package.    
       https://github.com/HuskyIsHere/innvestigate-application/archive/refs/heads/main.zip

    2.2 going inside innvestigate-application directory.  

       cd innvestigate-application 

3. Build Docker container.  
3.1 For build iNnvestiagte application first time using

       docker-compose up --build
     3.2 If you already build an container

       docker-compose up
4. Open innvestigate-application.  
4.1 Backend main port   

       http://localhost:8000/  

     4.2 Frontend main port   

       http://localhost:3000/home

5. Getting stop.    
5.1 Stopping a docker container.     

       docker-compose down

     5.2 Clearing memory after delete container     
     Note: This step using only when you want to delete an container and build new one please clearing up memory first

       docker builder prune --all

