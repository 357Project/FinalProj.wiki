Welcome to the FinalProj wiki!

1. clone the repo

   git clone https://github.com/357Project/FinalProj.git

2. go to the root directory and build the docker

    cd FinalProj/
    docker-compose build
    docker-compose up

3. open the CLI and make the migrations

    python manage.py migrate

4. create a super user

    python manage.py createsuperuser

5. run the docker

6. go to admin localhost (http://localhost:8000/admin) and add a dealership

7. create the relationship dealership user

8. save everything

    