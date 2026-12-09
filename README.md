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
mkdir <the wordpress damalis repository folder>/wordpress/theme
cd <the wordpress damalis repository folder>/wordpress/theme
git clone https://github.com/damalis/Vite-Starter-Theme .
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
        working_dir: ${WEBSERVER_DOC_ROOT}/theme
        volumes:
            - type: bind
              source: ./vite
              target: ${WEBSERVER_DOC_ROOT}/theme
            - 'html:${WEBSERVER_DOC_ROOT}'
        hostname: vite
        restart: unless-stopped
        ports:
            - '5173:5173'
        environment:
            NODE_ENV: 'production'
            TZ: '${LOCAL_TIMEZONE}'
        labels:
            - 'docker-volume-backup.stop-during-backup=true'
        command: bash -c "apt-get update && apt-get upgrade -y && npm install && composer install && npm run setup && npm run build"
```
