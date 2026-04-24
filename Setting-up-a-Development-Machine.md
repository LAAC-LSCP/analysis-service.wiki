I've noticed these containers don't tend to work on many types of machines. For instance, my M3 Macbook doesn't play well, in part due to the newer ARM architecture, and in part due to the lack of OS support for certain dependencies in the Dockerfiles.

In any case, I'm struggling to build these files locally.

For this reason I personally prefer working on a virtual machine. The big 3 cloud providers—AWS, GCP and Azure—offer offer pretty nice free tiers with plenty of credit. Remember to get in the habit of shutting down your VM after using it.

Once you have a new VM provisioned. Let's say it's a Ubuntu/Debian machine. Start by adding docker and docker compose to your VM.

```bash
sudo apt update
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
```

Now we want to clone the repository. Let's clone into your home directory since it's just a bare VM
```bash
cd
sudo apt install -y git
```

It appears that sometimes git is already added by default (e.g., on GCP).

Before we can clone you need to set up SSH authentication. I won't go into the details, but they can be found [here](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

```bash
git clone git@github.com:LAAC-LSCP/analysis-service.git
```

And now you should be ready for development.

### Connect VSCode to your Development Machine
Things are a little more streamlined if you connect your IDE as well. I use VSCode together with the Remote - SSH extension.

Add this to your local `~/.ssh/config`, remember to add 

```
Host my-elsi-dev-vm
    HostName <your-vm-external-ip>
    User <your-remote-username (use `whoami` to see)>
    IdentityFile <~/.ssh/your-gcp-private-key (e.g., ~/.ssh/id_ed25519)>
```

Note that this certain rules can overshadow this rule, e.g., if you have a `Host *` block further up above this one.

You also need to add the ssh public key to the VM itself under the `authorized_keys` file.

Click the remote explorer icon on the sidebar (left sidebar by default). Click the arrow next to your vm to connect. Now you can cook.

### Install the Rest
Install pipx

```bash
sudo apt install -y pipx
pipx ensurepath
```

And the CI tools

```bash
pipx install poetry
pipx install black
pipx install isort
pipx install mypy
pipx install flake8
pipx install autoflake

pipx ensurepath

source ~/.bashrc
```

### Systemd to Auto-Start the Containers on Boot
You might want to test out the auto-start behavior of the production machine. You can mimick it easily.

Save the below to `/etc/systemd/system/echoservice.service`. It can be useful if you don't want to have to start it up each time.

```
[Unit]
Description=Echoservice Docker Compose
After=docker.service
Requires=docker.service

[Service]
Type=oneshot
RemainAfterExit=yes
WorkingDirectory=/path/to/elsi/repo (where the dockerfile is)
ExecStart=/usr/bin/docker compose --env-file .env.test -f docker-compose.dev.yml up -d
ExecStop=/usr/bin/docker compose --env-file .env.test -f docker-compose.dev.yml down

[Install]
WantedBy=multi-user.target
```

You could even configure it to wipe the outputs folder on startup
```
ExecStartPre=/bin/rm -rf /path/to/outputs/ (outputs are found in .../analysis-service/tests/dummy_datasets/*/outputs)
```