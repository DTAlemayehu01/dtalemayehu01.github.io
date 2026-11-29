+++
title = "Instagram Messages In Emacs"
date = 2026-11-27
draft = false
subtitle = "Aka. using Matrix but it's really the same difference"
+++

## Raise Your Hand If You Get Distracted on Instagram 👋🏿 {#raise-your-hand-if-you-get-distracted-on-instagram}

Every digital traveler's journey comes to the point where they find the ranked lobbies that categorize you based on how much screen time you have and how much access to your personal information Instagram has.
If you are curious the lobbies are as follows, descending in order of prestige:

-   Billionaire
-   Boomer
-   Employed
-   Unemployed Doomscroller
-   Keyboard Warrior/Grifter
-   Permanent Underclass

But we also find that using Instagram distraction free is very difficult thanks to novel engagement tactics such as "ragebait", "FOMO", and "algorithmic content."
In sight of the prestigious billionaire tier, I intended to combat this by using an API to access Instagram DMs privately but found out there was a better and more convenient way.
Do be wary though, you do run a risk of having your Instagram account banned for this.
I'm just more than happy to put mine on the line since I've previously gone [Instagram free]({{< relref "you-should-have-a-blog/#digital-presence-my-page-my-rules" >}}) and as long as you're not using this method for automated abuse you'll more than likely be fine.[^fn:1]
Do note though, this guide mainly serves as an "overview" of how to set it up[^fn:2] so consider this supplementary reading with any documentation I may have linked since it'll go over critical steps such as setting up `docker` on your server and self-signing your web service with `letsencrypt`.


## The Method<sup>TM</sup> {#the-method}


### The Lore {#the-lore}

In the world before, bridging messages was a scary prospect.
Do you recall the [Sunbird controversy](https://pc-tablet.com/sunbirds-unsafe-imessage-bridge-returns-heres-why-you-should-avoid-it/163321/)?
For the unacquainted, they were exposed for storing plenty of user iMessage data raw while fronting as a service to bridge iMessage texts to Android.
But it's not like they were doing anything crazy.
By relying on a set of bridges that act as communications intermediaries for the [Matrix](https://matrix.org/) communication protocol we can achieve something far superior and more secure.
[Beeper](https://www.beeper.com/) also provided a similar service and developed quite a few of these bridges but were similarly [blocked by Apple](https://www.theverge.com/2023/12/21/24010952/beeper-android-imessage-android-shut-down).[^fn:3]
There are plenty of reasons to use Matrix but we'll be exploiting the multitude of bridges for Matrix.
For now, all you need to know is that a bunch of computer people got together and did exactly this:

{{% figure src="standards_2x.png" alt="xkcd complains about messenging standards" class="center" %}}
Link: <https://xkcd.com/927/>
{{% /figure %}}

And then said "wait let's actually make sure these other messaging protocols can work with our cool protocol" and thus Matrix was born, with features such as end-to-bridge encryption and self-hosted end-to-end encryption.


### Step 0. The Plot {#step-0-dot-the-plot}

So to set up our bridge we'll need to organize a couple of things at a bare minimum:

-   An Instagram account to bridge (obvi, can be private/public/business)
-   A computer to run the Matrix communication server and bridge
-   A client to connect to the matrix bridge.

Of course, this is all pretty involved so if you're not really interested in reading the documentation for all of this or learning the complexities of running a home server I'd recommend just using Beeper instead.[^fn:4]


### Step 1. Setup a homeserver {#step-1-dot-setup-a-homeserver}

This means a lot of different things so I'm not going to provide a full guide here.[^fn:5]
Rather here's a few options you could look into:

-   Deploy a Virtual Personal Server (VPS) on the cloud and host the Matrix server there
-   Buy or repurpose an old computer to run the server on.[^fn:6]
-   Run it locally on your own laptop

For simplicity's sake I'm going to walk through setting up the bridge on a separate home server with the assumption you want to access it publicly which comes with some implications:

-   Not the most secure setup (you could hide your service behind a VPN and I won't be discussing ensuring encryption)
-   Won't run on your laptop using up your resources
-   You'll need to obtain a domain name from a domain name provider[^fn:7]<sup>, </sup>[^fn:8]
-   You'll need to sign your SSL certificates with something like `letsencrypt` for `https` access (IMPORTANT!)

I'm also going to assume you're using `docker` and `nginx` since these are standard tools for managing public home server services and make setup a breeze once you have these configured.


### Step 2. Get a Docker Image {#step-2-dot-get-a-docker-image}

The simplest way to get this up an running is to spin up a container[^fn:9] with `docker compose` so we'll need to get that configuration ready.
We're going to use [Continuwuity](https://continuwuity.org/)'s implementation of the Matrix standard since its a lightweight performant implementation.
We also have a few other services we're using as well:

-   `unbound`: A cached DNS resolver as an alternative to docker's bridge resolver (very slow for federation!)
-   `mautrix-meta`: The bridging service that will give us our Instagram DMs

Sources used to make the file:

-   <https://continuwuity.org/deploying/docker>
-   <https://continuwuity.org/guides/dns>

The below file is almost ready as-is minus some obfuscated secrets but we'll walk through it below with some important call-outs:

-   For `networks.proxy.ipam.config` we change our subnet to a custom address for the container
-   Also the `matrix.example.com` domain is a place holder for your previously acquired Namecheap domain.
-   There are some important lines to keep track of so I'll highlight them for convenience

<!--listend-->

```yaml { title="./docker-compose.yaml" hl_lines="6 14 23 49" }
networks:
  proxy:
    ipam:
      driver: default
      config:
        - subnet: "10.10.10.0/24"
services:
  unbound:
    # ...
    container_name: matrix-unbound
    image: docker.io/madnuttah/unbound
    networks:
      proxy:
        ipv4_address: 10.10.10.20
  mautrix-instagram:
    container_name: mautrix-instagram
    image: dock.mau.dev/mautrix/meta:ig-latest
    restart: unless-stopped
    volumes:
    - ./mautrix-instagram:/data
    networks:
      proxy:
        ipv4_address: 10.10.10.30
  homeserver:
    image: "forgejo.ellis.link/continuwuation/continuwuity:latest"
    restart: unless-stopped
    command: /sbin/conduwuit
    ports:

      # If your reverse proxy (nginx) is on the host, use this
      # and configure it to connect to `127.0.0.1:8008`
      - 127.0.0.1:8008:8008

      # If your reverse proxy is on another machine, use this
      # and configure it to connect to <this-machine-ip>:8008
      # - 8008:8008

      # If your reverse proxy is a docker container on the same network,
      # comment out the entire `ports` section, and configure it to connect to `continuwuity:8008`

    networks:
      - proxy

    volumes:
      - ./continuwuity-data:/var/lib/continuwuity
      - ./continuwuity-resolv.conf:/etc/resolv.conf # use custom resolvers rather than Docker's
      #- ./continuwuity.toml:/etc/continuwuity.toml
    environment:
      CONTINUWUITY_SERVER_NAME: matrix.example.com # EDIT THIS
      CONTINUWUITY_DATABASE_PATH: /var/lib/continuwuity
      CONTINUWUITY_ADDRESS: 0.0.0.0
      CONTINUWUITY_PORT: 8008
      #CONTINUWUITY_CONFIG: '/etc/continuwuity.toml' # Uncomment if you mapped config toml above

      ## (Optional) Serve .well-known files to tell others to reach Continuwuity on port :443
      ## If you do this, remove all routes to port :8448 on your reverse proxy
      # CONTINUWUITY_WELL_KNOWN: |
      #     {
}
```

Next we also need to setup a TOML configuration for the server with some important options:

-   An example config lives [here](https://continuwuity.org/reference/config).
-   `global.allow_registration = true` to allow signups
-   `global.well_known.client` should be the domain of your matrix server
-   `global.oauth.compatibility_mode` to allow oauth and no oauth signups

The full config is lengthy so here's a truncated version.

```toml { title="./continuwuity.toml" }
[global]
allow_registration = true
[global.tls]
[global.well_known]
client = "https://matrix.example.com" # Same as the compose file's domain!
[global.matrix_rtc]
[global.oauth]
compatibility_mode = "hybrid"
```

We already setup an alternative DNS resolver to docker's default due to how matrix handles federation being too complex for Docker's default resolver.
This has some implications like setting static IP's to our bridge.
So we set our DNS server to be the same address as the IPv4 address of `unbound` in the `docker-compose.yaml`.

```cfg { title="./continuwuity-resolv.conf" }
nameserver 10.10.10.20
```

Finally, we configure `mautrix-meta` to finalize our Instagram bridge.
Here's an abbreviated version of the important options I had to manually configure.

-   You should also follow [here](https://docs.mau.fi/configs/mautrix-instagram/latest) for a more in-depth example configuration
-   And the most comprehensive explanation will be in the [docs](https://docs.mau.fi/bridges/general/using-bridges.html).

<!--listend-->

```yaml { title="./mautrix-instagram/config.yaml" hl_lines="3 9-10 15 18 29-30 37" }
network:
    thread_backfill:
        batch_count: -1
        batch_delay: 2s
        max_concurrent: 0
bridge:
    permissions:
        "*": relay
        "example.com": user
        "@admin_username:matrix.example.com": admin # matrix server public domain
database:
    type: "sqlite3-fk-wal"
    uri: "/data/mautrix-instagram.db?_txlock=immediate" # typical settings for sqlite db
homeserver:
    address: http://continuwuity-matrix-homeserver-1:8008 # matrix server docker name and docker port, not your domain!
    domain: matrix.example.com
appservice:
    address: http://10.10.10.30:29330 # The ipv4 address we set in the docker-compose.yaml for mautrix-instagram
    public_address: https://bridge.example.com # placeholder since we won't expose our bridge container publically
    hostname: 0.0.0.0 # binds to all network inferfaces
    port: 29330
    id: instagram
    bot:
        username: instagrambot
        displayname: Instagram bridge bot
        avatar: mxc://maunium.net/JxjlbZUlCPULEeHZSwleUXQv
    ephemeral_events: true
    async_transactions: false
    as_token: "randomly-generated in registation.yaml" # We'll come back to this.
    hs_token: "randomly-generated in registation.yaml"
    username_template: instagram_{{.}}
double_puppet:
    servers:
        anotherserver.example.org: https://matrix.anotherserver.example.org # placeholder
    allow_discovery: false
    secrets:
        matrix.example.com: as_token:random-string # we'll come back to this later
```

Initial setup is finally done!
You can now step into greatness with the following command:

```sh
sudo docker compose up -d
```


### Step 3. Get a Reverse Proxy {#step-3-dot-get-a-reverse-proxy}

Nice! But now we need to actually register an account on our container using a [Matrix client](https://matrix.org/ecosystem/clients/) which requires[^fn:10] accessing it over a domain.
So we'll use `nginx` to setup a reverse proxy that'll allow us to connect to the container.

-   A full setup guide for `nginx` is kind of out of scope for this tutorial but there are plenty of guides to help setup `nginx`.

<!--listend-->

```cfg { title="/etc/nginx/sites-available/continuwuity.conf" }
server {
    server_name matrix.example.com;

    # Need to listen on 80 to recieve cert from letsencrypt, removed by certbot
    listen 80 ssl default_server;
    listen [::]:80 ssl default_server;

    #
    listen 8448 ssl default_server;
    listen [::]:8448 ssl default_server;

    location ~* ^(\/_matrix|\/_synapse|\/_client|\/_continuwuity) { # Very important!
            proxy_pass http://localhost:8008;
            proxy_set_header X-Forwarded-For $remote_addr;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_set_header Host $host;
            client_max_body_size 50M;
    }

    # These sections are required for client and federation discovery
    # (AKA: Client Well-Known URI)
    # Also matrix.example.com is a placeholder
    location /.well-known/matrix/client {
            return 200 '{"m.homeserver": {"base_url": "https://matrix.example.com"}}';
            default_type application/json;
            add_header Access-Control-Allow-Origin *;
    }
    location /.well-known/matrix/server {
            return 200 '{"m.server": "matrix.example.com:443"}';
            default_type application/json;
            add_header Access-Control-Allow-Origin *;
    }
}
```

This config will change once we run `certbot` but for now let's establish our enabled websites:

-   The path must be absolute because the Unix linking utility doesn't behave well with relative paths

<!--listend-->

```sh
ln -s /etc/nginx/sites-available/continuwuity.conf /etc/nginx/sites-enabled
```

And double check we've allowed our server to serve web ports:

```sh
ufw allow 80
ufw allow 443
```

However, we now have an SSL problem.
If you haven't already setup `certbot` you're gonna want to follow the prompts that come after running:

```sh
certbot --nginx
```

And make sure we have auto renewal on our certificates:

```sh
crontab -e
```

And insert the following to renew certificates every month (certificates expire after 3)

```text
0 0 1 * * certbot --nginx renew
```

And if you already have `certbot` you can just grab the new cert for your subdomain:

```sh
certbot certonly --nginx -d matrix.example.org
```

Boom now `systemctl reload nginx` and you're GTG!


### Step 4. Registering the App Service {#step-4-dot-registering-the-app-service}

Wowow you (hopefully) have a successful matrix server!
Self-registration should be ready to go now but the client will likely ask for a registration token to make the admin (you) account which we can find in the logs for our docker file.

-   Here's an example of checking the logs in a folder containing `docker-compose.yaml`

<!--listend-->

```sh
cd /opt/continuwuity # contains
docker compose logs
```

And now we're in our matrix server!
There should be an admin room where we're going to register the appservice.
We can send the following message to register the app

````md { hl_lines="4-6 11 13" }
!admin appservices register
```
id: instagram
url: http://10.10.10.30:29330
as_token: string # set to random string, must be equal to the appservice.as_token in mautrix-instagram/config.yaml
hs_token: string # set to random string, must be equal to the appservice.hs_token in mautrix-instagram/config.yaml
sender_localpart: string # random, not really relevant
rate_limited: false
namespaces:
    users:
        - regex: ^@instagrambot:matrix\.example\.com$
          exclusive: true
        - regex: ^@instagram_.*:matrix\.example\.com$
          exclusive: true
de.sorunome.msc2409.push_ephemeral: true
receive_ephemeral: true
```
````

And we verify the service is registered

````md
!admin appservices list
````

Where we should hopefully have a service named `instagram` available now.
We're at a functional level now but we should really setup "[double puppeting](https://docs.mau.fi/bridges/general/double-puppeting.html)" for our server so our Matrix account can automatically join DMs with our friends.

````md { hl_lines="5-6 11" }
!admin appservices register
```
id: doublepuppet
url: # leave unset
as_token: string # random string, must be equal to double_puppet.secrets in config.yaml
hs_token: string # unused but must be set to random string =/= to as_token
sender_localpart: string # unused
rate_limited: false
namespaces:
  users:
  - regex: '@.*:matrix\.example\.com'
    exclusive: false
```
````

Again double check the app services are correctly listed.


### Step 5. Profit {#step-5-dot-profit}

So all of the hard stuff is done now!
Following the [docs](https://docs.mau.fi/bridges/go/meta/authentication.html) all we have to do is open up a new chat with our bridge bot `@instagrambot:matrix.example.com` and in my case type in `login android` and follow the bot!
Upon successful completion, previous Instagram chats should begin to populate in a new space under your Instagram account's name allowing you to respond to and DM anyone in your chats!
This works with group chats, one-on-ones, so on and on...
And another underrated feature of this bridge is that you have no need to open up Instagram to view the reel your friend sends you!

{{% figure src="./vegeta.gif" alt="holee opsec" class="center" %}}
\#opseclevel9000
{{% /figure %}}

Happy texting!

[^fn:1]: Pending updates, if this method is banned for me.
[^fn:2]: I find something like this helpful to cross reference with in-depth instructions to understand how docs get written.
[^fn:3]: Moreso for "security risks" than actually exposed negligent activity
[^fn:4]: Be mindful of the privacy risks and read their privacy policy!
[^fn:5]: <https://landchad.net/> provides a great jumpstart guide to setting up a server
[^fn:6]: "Computer" is general here, including Pis, Androids, Laptops, Desktops, etc. + pro-tip if you're in Boulder you should checkout CU Boulder's surplus store for cheap hardware!
[^fn:7]: I used to use [NoIP](https://www.noip.com/) but now I use [Namecheap](https://www.namecheap.com/), I like both no complaints :)
[^fn:8]: Be advised domain registrars can revoke a domain if it's being used to host abusive content.
[^fn:9]: Just a virtual machine that controls an application's access to network and hardware resources to make deployment consistent across platforms
[^fn:10]: Unless you're doing it over localhost but that's neither here nor there
