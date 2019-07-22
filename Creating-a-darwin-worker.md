In order to use concourse-query-user as an example in your pipeline, you must have a Concourse darwin worker running on a machine that you wish to use to query a user. This guide will help you set up a darwin worker.

The purpose of a Concourse darwin worker is to support OS specific things like running Xcode-related tasks for iOS development and of course querying a user all while communicating with Concourse's web UI. A Concourse darwin worker generally runs some task on a dedicated machine instead of within a docker container.

### Follow these steps to create a Concourse darwin worker:

1.) Make a directory for darwin worker files:  
* `mkdir -p /usr/local/concourse/work_dir` 
* `mkdir -p /usr/local/concourse/keys` 

2.) Create a ssh key so that the darwin worker and web UI can communicate:  
* `ssh-keygen -t rsa -f /usr/local/concourse/keys/worker_id_rsa -N ''` 

3.) Add the darwin worker's public key to your concourse server's list of authorized keys:  
* `cat worker_id_rsa.pub >> concourse-docker/keys/web/authorized_worker_keys` 
   * Note: This step assumes you have set up concourse docker from: [concourse-docker](https://github.com/concourse/concourse-docker)

4.) Restart concourse:  
* `docker-compose down && docker-compose up -d` 

5.) [Download Concourse](https://github.com/concourse/concourse/releases/latest) and place it in `/usr/local/concourse`  
   * You should have the folders: bin, fly-assets, keys, & work-dir all in the `/usr/local/concourse` folder 

6.) Write a script to start the Concourse darwin worker
* You can look at `run-darwin-worker.sh` contained in this repo for reference

7.) Run Concourse darwin worker