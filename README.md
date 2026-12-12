# [full stack vite for everyone with damalis repository](https://github.com/damalis/full-stack-vite-for-everyone-with-damalis-repository)

If You want to customized theme a Wordpress with Vite at short time;

#### Full stack Vite WordPress:
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)](https://vite.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=node.js&logoColor=white)](https://vite.dev/)
[![Damalis GitHub Repositories](https://img.shields.io/badge/Damalis-Repositories-181717?style=flat&logo=github)](https://github.com/damalis?tab=repositories)

### How to 

download with

```
git clone <wordpress damalis repository>
cd <the wordpress damalis repository folder>
mkdir ./vite
git clone https://github.com/damalis/Vite-Starter-Theme.git ./vite/.
```

add the below code snippets in "docker-compose.yml" file.

```
    vite:
        depends_on:
            - wordpress
        image: 'node:latest'
        container_name: vite
        networks:
            - backend
        working_dir: ${WEBSERVER_DOC_ROOT}/wp-content/themes/Vite-Starter-Theme
        volumes:
            - 'html:${WEBSERVER_DOC_ROOT}'
            - type: bind
              source: ./vite
              target: '/tmp/vite'
        hostname: vite
        restart: unless-stopped
        ports:
            - '5173:5173'
        environment:
            TZ: '${LOCAL_TIMEZONE}'
        labels:
            - 'docker-volume-backup.stop-during-backup=true'
        command: bash -c "apt-get update && apt-get upgrade -y && apt-get install -y php-simplexml composer && npm install && composer install && cp -a /tmp/vite/. ${WEBSERVER_DOC_ROOT}/wp-content/themes/Vite-Starter-Theme/ && && chown -R www-data:www-data ${WEBSERVER_DOC_ROOT}/wp-content/themes/Vite-Starter-Theme/ && npm run setup && npm run build && tail -f /dev/null && docker-entrypoint.sh node"

```

then

```
chmod +x install.sh
LC_ALL=C.UTF-8 ./install.sh # LC_ALL=C.UTF-8 if not os language english
```

and Activate the theme from the WordPress admin panel.
