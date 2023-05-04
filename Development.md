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
- github cli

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
    - Recommend setting a .wslconfig in your users folder to limit docker ram usage (recommend at least 8gb of ram, or 10gb for faster map loading)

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
In order to Seed the database with test data run
  ```bash
  make db-seed
  ```
  ```bash
  docker logs psp-db
  ```
  ```bash
  docker-compose up -d geoserver
  ```
  ```bash
  cd tools/mayan-edms
  docker-compose --profile all up -d
  ```
Note: Make sure API_URL=http://localhost:5000/  found in `/frontend/.env` before running the solution. 

7.  Once running you can now start using the solution - [http://localhost:3000](http://localhost:3000)

    For git developer workflow instructions, see [GitHub Workflow](https://github.com/bcgov/PIMS/wiki/GitHub-Workflow).


8.  required make commands to start developing (assuming above steps already completed:
    make keycloak-sync

9. **The majority of the team does not use the frontend or backend docker containers for day-to-day development. Preferring to use node and dotnet to run the frontend and backend directly. To do this, manually stop the containers for the backend and frontend. Next, manually start the frontend in your preferred development tool for React by running npm start, and then run the backend in your preferred development tool for .Net Core .**

## Recommended vscode extensions
While there is no set list of "required" vscode extensions, the following are used by many team members and are helpful
1. GitLens
2. Jest/Jest runner + coverage gutters
3. ESLint
4. Prettier
