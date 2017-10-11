* Clone the Git repository

        git clone https://github.com/laingsoft/BioLargo.git

* Inside of the folder, build the docker image

        docker-compose build

* Apply the database migrations

        docker-compose run web python migrate

* Start the development server

        docker-compose up