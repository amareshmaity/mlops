## Install airflow:
Install airflow directly with pip.

* Ensure you have Python (version 3.10 to 3.14) and pipx installed on your system. 
* Run the following command in your terminal to start Airflow in standalone mode: 

```bash
pipx run apache-airflow standalone
```

* This command automatically sets up an SQLite database, creates an auto-generated admin password, and starts the system.
* Open your browser and go to http://localhost:8080 to access the Airflow user interface.

Guide:
* [https://airflow.apache.org](https://airflow.apache.org/docs/apache-airflow/stable/installation/index.html)
* [https://airflow.apache.org](https://airflow.apache.org/docs/apache-airflow/stable/start.html)

<br/>

## `pip` VS `astro cli` installation:
The previous command (`pipx` run apache-airflow standalone) installs the native, community-managed open-source distribution of Apache Airflow directly onto your machine using Python's package management tools.

`Astro` (specifically the Astro CLI) is a separate open-source command-line tool created by Astronomer. It simplifies Airflow development by running Airflow inside Docker containers instead of directly on your host machine's Python environment.
Here is how they differ:

| Feature | Community Standalone (pipx) | Astro CLI (astro) |
|---|---|---|
| Environment | Runs directly on your local Python system | Runs inside Docker containers |
| Prerequisites | Python and pipx | Docker and the Astro CLI binary |
| Project Structure | You manage directories manually | Creates a standardized project folder structure |
| Best For | Quick, lightweight testing without Docker | Professional local development matching production |



