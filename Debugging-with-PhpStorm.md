This is a quick guide to get you going with this Docker project, xDebug and PhpStorm.

**PHP Preferences**
1. Open up preferences and go to `Languages & Frameworks` > `PHP`.
1. Click the ... next to the **CLI Interpreter**.
   * Click **+**
   * Select "From Docker, Vagrant, Remote ..."
   * Select () Docker Compose
      * Server: Docker
      * Configuration file(s):  ./docker-compose.yml
      * Service: wordpress-php
      * [ OK ] [ OK ]
   * [ Apply ]
1. Select `Languages & Frameworks` > `PHP` > `Servers`.
1. Click **+**
   * Name: <anything>
   * Host: _
   * Port: 80
   * Debugger: Xdebug
   * [x] Use path mapping...
      * Project files
         * wordpress/core : /app/wordpress/core  
         * wordpress/wp-admin : /app/wordpress/core/wp-content  
1. Select `Languages & Frameworks` > `PHP` > `Debug`.
   * Xdebug
      * Debug port: `9000` [x] Can except external connections
1. [ Apply ] [ OK ]

**Run Debugger**  

`Run` > `Start Listening for PHP Debug Connections