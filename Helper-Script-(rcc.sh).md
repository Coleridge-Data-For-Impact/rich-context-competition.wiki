_Note: This documentation also applies to the script `rcc_log_output.sh` in `/bin`, a wrapper around `rcc.sh` that accepts the same commands, stores all output to a file in addition to displaying it on the screen._

### rcc.sh actions - setup and cleanup

* **`init`** performs all set up needed to initialize a base competition folder from a copy of this git repo. On an empty directory, this will copy example "`./data`" and "`./project`" folders into the base folder and put in place a copy of "`config.sh`", "`rcc.sh`", and a basic functional "`DockerFile`" template with example commands. When run on an already initialized folder, it will reset the default "`data`" and "`project`" folders and grab an updated copy of the "`rcc.sh`" script, but leave the "`config.sh`" and "`Dockerfile`" files alone.

* **`reset-data-folder`** - Replaces the folder "`./data`" in the root folder with a copy of the default dev fold data folder. If a "`./data`" folder is already present, archives it to "`./archive/YYYY-MM-DD-HH-MM-SS`".

* **`reset-project-folder`** - Replaces the folder "`./project`" in the root folder with a copy of the default template project folder. If a "`./project`" folder is already present, archives it to "`./archive/YYYY-MM-DD-HH-MM-SS`".

* **`reset-config-file`** - Replaces the file "`./config.sh`" in the root folder with a copy of the default "`./config.sh`". If a "`./config.sh`" file is already present, archives it to "`./archive/YYYY-MM-DD-HH-MM-SS`".

* **`reset-dockerfile`** - Replaces the file "`./Dockerfile`" in the root folder with a copy of the default example "`./Dockerfile`". If a "`./Dockerfile`" file is already present, archives it to "`./archive/YYYY-MM-DD-HH-MM-SS`".

* **`reset-rcc-script`** - Replaces the file "`./rcc.sh`" in the root folder with a copy of the default "`./rcc.sh`". If a "`./rcc.sh`" file is already present, archives it to "`./archive/YYYY-MM-DD-HH-MM-SS`".

_NOTE: for all "`reset-*`" actions, if a file or folder is replaced in the base folder, the original will first be archived in a folder named "`archive/YYYY-MM-DD-HH-MM-SS`" created off the root submission folder, and a message will be output by the "`rcc.sh`" script telling you something was archive._

### rcc.sh actions - docker image actions

* **`build`** will create a local docker image from the DockerFile in this repository. By default, does not use a cache, so you get latest from git repo, remote package repositories, etc. every time.
	
	If successful, you should see in the final lines of output something like: 

	`Successfully built 0c5fd3e0cdf4
	 Successfully tagged my_rcc:latest`


* **`build-no-cache`** will create a local docker image from the DockerFile in the root of the folder, without use of cache so you get latest from git repo, remote package repositories, etc. every time.

* **`build-use-cache`** will create a local docker image from the DockerFile in this repository, using cache of layers as docker deems it appropriate to minimize the time it takes to build.

* **`remove-docker-image`** will use the "`docker rmi`" command to delete your image, so you can rebuild it from your Dockerfile. You must "`stop`" your container before the image can be removed.

### rcc.sh actions - running the docker container

* **`run`** will mount the folder specified in the variable `PROJECT_FOLDER_PATH_IN` to "`/project`" and the folder specified in `DATA_FOLDER_PATH_IN` to "`/data`" in the container, then run the code stored in file "`/project/code.sh"`. The data folder will be formatted as specified below, and your code should be able to run against any data folder that fits this specification. _NOTE: In order to re-run, you must "`./rcc.sh stop`" before you can "`./rcc.sh run`" again._

* **`run-interactive`** will run the container with a interactive bash shell instead of running in the background as with `run`. This is useful during development or debugging.

* **`stop`** stops the container to start fresh. _NOTE: After you "`./rcc.sh run`", you must "`./rcc.sh stop`" before you can "`./rcc.sh run`" again._

* **`run-stop`** combines "`./rcc.sh run`" and then "`./rcc.sh stop`", for quick repeated executions.

### rcc.sh actions - evaluating a model 

* **`evaluate`** compares the baseline for the dev fold with output in the current configured data folder's output directory. Uses the official evaluation script to calculate and output precision, recall and accuracy.
