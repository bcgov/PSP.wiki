# Development

Development is currently supported through the use of Docker containers, and or local development with VS Code and Visual Studio 2019.
Although any IDE that supports the languages should work.

## Computer Setup

Install the following applications.

- [VS Code](https://code.visualstudio.com/download)
- [Docker Desktop](https://www.docker.com/get-started)
- [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
- [Github Cli](https://github.com/cli/cli)
- [SQLCMD](https://docs.microsoft.com/en-us/sql/tools/sqlcmd-utility?view=sql-server-ver15)
- SSMS

### Windows

- [GitBash](https://git-scm.com/) (recommended to use git bash when running `make` commands).
- [chocolately](https://docs.chocolatey.org/en-us/choco/setup).
- **make** with command `choco install make`.  Tutorial [Here](https://stat545.com/make-windows.html) for installing **make** and updating your PATH.
- dotnet cli and dotnet 6 sdk
- npm (nvm recommended)

### MacOS

- [Homebrew](https://brew.sh/)
- **coreutils** with command `brew install coreutils`. 

## Initial Setup

1.  Create a fork of the repository [https://github.com/bcgov/pims](https://github.com/bcgov/pims).

2.  Clone the forked branch you want work on. If using Docker, ensure you are using a local (not network) drive.

    ```bash
    git clone https://github.com/[username]/bcgov/pims
    ```

3.  Generate the `.env` files required to run the solution. You will be prompted for usernames, pick ones of your choosing. 
    After generating the files, you may edit the randomly generated password (it's used in multiple `.env` files).

    ```bash
    ./scripts/gen-env-files.sh
    ```

Manually copy secrets into your /source/backend/api .env file as per https://confluence.th.gov.bc.ca/display/PIMS/Development+secrets

4.  Configure **Docker Desktop**

    - General > "Use WSL 2 based engine": needs to be unchecked
    - Resources > File Sharing: add /path/to/PIMS, click "Apply & Restart" 

5.  Setup your local development container environment. This will require installing `.NET Core CLI` .
Follow the below commands for container environment setup.

  ```bash
  make start up
  ```
In order to show the running containers
  ```bash
  docker ps
  ```
  ```bash
  docker-compose up database
  ```
  ```bash
  docker-compose up -d database
  ```
In order to start the MS SQL Server and to run the scripts . 
  ```bash
  docker logs psp-db
  ```
In order to Seed the database with test data and PSP_PIMS_S23_00 is the targeted sprint.
  ```bash
  make db-seed n=PSP_PIMS_S23_00
  ```
  ```bash
  docker logs psp-db
  ```
  ```bash
  docker-compose up -d geoserver
  ```
Note: Make sure API_URL=http://localhost:5000/  found in `/frontend/.env` before running the solution. 

7.  Once running you can now start using the solution - [http://localhost:3000](http://localhost:3000)

    For git developer workflow instructions, see [GitHub Workflow](https://github.com/bcgov/PIMS/wiki/GitHub-Workflow).

## Make Scripts

To simplify development once the initial setup is complete, you can use the `make` commands. 

```bash
make help
```
