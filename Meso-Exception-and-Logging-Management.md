### **Meso Exception and Logging Management **

Updated 9.27.19

### **Exception Reporting:**

Exception reporting helps alert developers when there is a bug or crash the moment it happens. This allows developers to fix the bug without waiting on users to communicate the bug or issue. For example, if there is a bug or an app crash, a developer will be able to see information about that bug or crash. This information may include which user was logged in, which version of the android app, and/or the full stacktrace of the exception.

For exception reporting, we use a service called [Rollbar](http://rollbar.com), which is a real-time exception reporting service for Ruby and other languages. The Rollbar service will alert you of problems with your code and help you understand them. We have a rollbar library on all the clients (android apps, web, and backend) to be used to manually report issues in places in the code where unexpected things happen. When an error is reported, the errors will appear on the rollbar website. Rollbar also supports various different [integrations](https://rollbar.com/integrations/), if you’d like to set up alerts via other work management tools. 

### **System logs:**

Each docker container has their own logs. In order to show the logs you can run the `docker logs <container_id>` command.

If you want to stream logs while actually hitting the API, you can run `docker logs -f <container_id>`

### **Logging best practices:**

Logs will infinitely grow in their own respective docker container. We recommend either two strategies:

Option 1: 

* Drain the logs to a cloud service like [logDNA](https://logdna.com/) that will keep track of logs. You can see how this is set up in the infrastructure repository under the filename: docker-compose.staging.yml. There is a container called logspout that is configured to send logs to logDNA.

Option 2:

* If cloud storage for logs is not an option, we recommend capping the amount of storage each docker container has to store logs. This would require modifications to the docker-compose.yml file and adding a max-file and max-size limits.

    * More information can be found here: 

        * [https://docs.docker.com/config/containers/logging/configure/#limitations-of-logging-drivers](https://docs.docker.com/config/containers/logging/configure/#limitations-of-logging-drivers)

        * [https://medium.com/@Quigley_Ja/rotating-docker-logs-keeping-your-overlay-folder-small-40cfa2155412](https://medium.com/@Quigley_Ja/rotating-docker-logs-keeping-your-overlay-folder-small-40cfa2155412)

    * I.e. Add `logging` section to every container on docker-compose.yml. 

  app:

    container_name: app

    image: meso-health/meso:staging

    environment:

      - MESO_DATABASE_PASSWORD=$MESO_DATABASE_PASSWORD

      - ROLLBAR_ACCESS_TOKEN=$ROLLBAR_ACCESS_TOKEN

    ports:

      - "3000:3000"

    depends_on:

      - db

      - redis

    volumes:

      - dragonfly-data:/app/public/dragonfly/docker

**_    logging:_**

**_      driver: "json-file"_**

**_       options:_**

**_           max-file: 5_**

**_           max-size: 10m_**

