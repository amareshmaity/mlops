### 1. Instantiate the project

First instantiate the `etl_project` by running the below command in the terminal:

```bash
astro dev init
```

### 2. Create the `etl.py` under dags folder

### Note:

In this project, we will use docker:

1. Use `postgre sql` from docker. Create this container through docker-compose file
2. Create `etl` project image through `Dockerfile` and `docker-compose`
3. In this project we are using data from [nasa-planetary](https://api.nasa.gov/planetary/apod) through `nasa-api`
4. We will make connection of postgre-sql through postgre-connection-api
5. We will add these two apis to the astro UI
6. Then create all necessary code and run the project.
