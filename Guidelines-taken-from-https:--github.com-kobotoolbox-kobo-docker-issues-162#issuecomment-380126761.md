> 
> 
> Thanks for everyone's patience with this, and to @janknobloch for reporting the problem and helping others with workarounds.
> 
> It looks like the breaking change was [kobotoolbox/kobocat@6114ae9](https://github.com/kobotoolbox/kobocat/commit/6114ae9b1eab7153c54af9af6b028edd7d925080).
> ## 👉 **To fix your installation**
> 
> Until we write a fix that avoids this problem in the first place, please run this command in your `kobo-docker` directory:
> `docker-compose exec kobocat chown -R wsgi /srv/src/kobocat`
> ### How I came to this conclusion
> 
> For future reference, and in the spirit of open collaboration, here's the complete process I used to reproduce this and find the root cause:
> 
>     1. Set up a Linode 1024 instance (1 GB RAM, 1 CPU core, 20 GB disk configured with 512 MB of swap; **warning**: as you'll see below, this was not enough memory)
>        
>        * Ubuntu 16.04.4 LTS
>        * Docker version 18.03.0-ce, build 0520e24
>        * docker-compose version 1.20.1, build 5d8c71b
> 
>     2. Added DNS record so `*.issue-162.kbtdev.org` resolved to the IP of the Linode instance
> 
>     3. Obtained certificate from [Let's Encrypt](https://certbot.eff.org/lets-encrypt/ubuntuxenial-other.html)
>        
>        1. `add-apt-repository ppa:certbot/certbot`
>           `apt update`
>           `apt install certbot`
>        2. `certbot certonly --standalone -d kf.issue-162.kbtdev.org -d kc.issue-162.kbtdev.org -d ee.issue-162.kbtdev.org`
>        3. Double-checked resulting certificate with `openssl x509 -text -in /etc/letsencrypt/live/kf.issue-162.kbtdev.org/fullchain.pem | grep -A 1 'Subject Alternative'`
> 
>     4. Cloned this repository: `git clone https://github.com/kobotoolbox/kobo-docker` -> commit `23686b365d520c3e5d37b3df2c63894970a15613`
> 
>     5. Inside the `kobo-docker` directory:
>        
>        1. Symlinked server configuration for Docker Compose: `ln -s docker-compose.server.yml docker-compose.yml`
>        2. Pulled the Docker images: `docker-compose pull`
>           ```
>           docker images
>           REPOSITORY                                 TAG                 IMAGE ID            CREATED             SIZE
>           kobotoolbox/kpi                            latest              6c1684d8b6ea        23 hours ago        1.57GB
>           kobotoolbox/kobocat                        latest              3991302f35dd        8 days ago          1.43GB
>           kobotoolbox/rabbit                         latest              4bdede92e074        8 days ago          542MB
>           kobotoolbox/mongo                          latest              3a8c25dda589        8 days ago          775MB
>           kobotoolbox/postgres                       latest              2c237a7925d6        8 days ago          1.14GB
>           kobotoolbox/nginx                          latest              0670d0daba83        8 days ago          555MB
>           kobotoolbox/enketo-express-extra-widgets   1.55.6              f95d6d3995c8        3 months ago        841MB
>           ```
>        3. Modified `envfile.server.txt` to set the following variables:
>           ```
>           PUBLIC_DOMAIN_NAME=issue-162.kbtdev.org
>           KOBOFORM_PUBLIC_SUBDOMAIN=kf
>           KOBOCAT_PUBLIC_SUBDOMAIN=kc
>           ENKETO_EXPRESS_PUBLIC_SUBDOMAIN=ee
>           ENKETO_API_TOKEN=enketo-is-great
>           DJANGO_SECRET_KEY=django-is-helpful
>           KOBO_SUPERUSER_USERNAME=trouble
>           KOBO_SUPERUSER_PASSWORD=shoot
>           KOBO_SUPPORT_EMAIL=bounce-me@kbtdev.org
>           ```
>        4. Created `secrets` directory
>        5. Inside `secrets` directory:
>           
>           1. `cp /etc/letsencrypt/live/kf.issue-162.kbtdev.org/fullchain.pem ssl.crt`
>           2. `cp /etc/letsencrypt/live/kf.issue-162.kbtdev.org/privkey.pem ssl.key`
>        6. Started Docker containers in the foreground: `docker-compose up`
>        7. Ran out of memory while starting Enketo:
>           ```
>           enketo_express_1  | /etc/my_init.d/01_setup_enketo.bash: line 12:    10 Killed                  grunt
>           enketo_express_1  | *** /etc/my_init.d/01_setup_enketo.bash failed with status 137
>           ```
>        8. Hit CTRL+C to stop the Docker containers
>        9. Verified that it was memory exhaustion by checking `journalctl`: found `Out of memory: Kill process 10311 (grunt) score 384 or sacrifice child`
>        10. Added 768 MB of swap to the 512 MB I already had:
>            `dd if=/dev/zero of=/extra-swap bs=1M count=768`
>            `mkswap /extra-swap`
>            `swapon /extra-swap`
>        11. Re-ran `docker-compose up`
>        12. Waited several minutes for Enketo to build:
>            
>            * While building, `https://ee.issue-162.kbtdev.org/` returned `502 Bad Gateway`
>            * Once complete, it returned `Enketo Express for KoBo Toolbox is running!`
>        13. Logged in to `https://kf.issue-162.kbtdev.org/` as the superuser
>        14. Refreshed the page to cope with [kobotoolbox/kpi#1692](https://github.com/kobotoolbox/kpi/issues/1692)
>        15. Created a new form called "test form" with a single text question called "test question"
>        16. Saved, closed, and attempted to deploy the form
>        17. Received `No JSON object could be decoded` error 👈
>        18. Hit CTRL+C to stop the Docker containers
>        19. Set `KOBOCAT_DJANGO_DEBUG=True` in `envfiles/kobocat.txt`
>        20. Started Docker containers again, this time in the background: `docker-compose up -d`
>        21. Waited again for Enketo to finish building
>        22. Downloaded the XLS of "test form"
>        23. Clicked "Projects (Legacy)"
>        24. Uploaded the XLS of "test form"
>        25. Saw `OSError at /trouble/` / `[Errno 13] Permission denied: '/srv/src/kobocat/media/trouble'` (`trouble` is my username)
>        26. Ran `docker-compose exec kobocat chown -R wsgi /srv/src/kobocat`
>        27. Successfully deployed "test form" the usual way, by clicking the "DEPLOY" button

