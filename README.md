# docker-workshop
Workshop Codespaces

A few docker commands to get started.

docker --version

docker run -it ubuntu

lets us see the containers exited
docker ps -a

remove the exited containers
docker rm $(docker ps -aq)


add --rm to remove when exit
docker run -it --entrypoint=bash --rm python:3.9.16
# add -slim to get a smaller version

This allows us to set a volume where we can link files from our current directory and map it inside the container
docker run -it --entrypoint=bash -v $(pwd):/don/test --rm python:3.9.16

exit to exit

docker volume ls

docker network ls

docker network create pg-network

# Build image based on Dockerfile in working directory. Running container 'ingestion'
docker build -t taxi_ingest:v001 .

docker run -it --rm\
  --network=pipeline_default \
  taxi_ingest:v001 \
    --pg-user=root \
    --pg-pass=root \
    --pg-host=pgdatabase \
    --pg-port=5432 \
    --pg-db=ny_taxi \
    --month=2 \
    --target-table=yellow_taxi_trips_2021_2



# This runs the postgres container 'pgdatabase'
docker run -it --rm \
  -e POSTGRES_USER="root" \
  -e POSTGRES_PASSWORD="root" \
  -e POSTGRES_DB="ny_taxi" \
  -v ny_taxi_postgres_data:/var/lib/postgresql \
  -p 5432:5432 \
  --network=pg-network \
  --name pgdatabase \
  postgres:18

  
uv run pgcli -h localhost -p 5432 -u root -d ny_taxi


# Run pgadmin container to interact with database
docker run -it \
  -e PGADMIN_DEFAULT_EMAIL="admin@admin.com" \
  -e PGADMIN_DEFAULT_PASSWORD="root" \
  -v pgadmin_data:/var/lib/pgadmin \
  -p 8085:80 \
  --network=pg-network \
  --name pgadmin \
  dpage/pgadmin4


# These docker containers can all be compiled in docker-compose.yaml
docker-compose up

# bash command
cat to open files






uv package commands
pip install uv

this will initalize a virtual envinroment with this python version. separate from host machine python. 
uv init --python 3.13

you can compare with 'which python' command

uv run which python  # Python in the virtual environment
uv run python -V

which python        # System Python
python -V





# 'uv run' to run commands using the python commands or files in venv. 
'uv run python pipeline.py 10'

uv run python ingest_data.py \
  --pg-user=root \
  --pg-pass=root \
  --pg-host=localhost \
  --pg-port=5432 \
  --pg-db=ny_taxi \
  --target-table=yellow_taxi_trips



'uv add pandas pyarrow'
'uv add --dev pgcli'
uv add --dev jupyter

uv run jupyter notebook





