# CosmoLog documentation

Start here to download the lab, prepare a Linux VM, and follow Nova through 15 numbered challenges plus four optional side stories. Staff answers and vault passphrases are not published here.

## Setup and downloads

- [Download and setup guide](https://github.com/test3457890/CTFcosmolog/blob/main/docs/Setup.md)
- [Parrot Security OS, Kali Linux, Docker, and VirtualBox guide](https://github.com/test3457890/CTFcosmolog/blob/main/docs/Virtual%20Machine.md)
- [Documentation hub](https://github.com/test3457890/CTFcosmolog/blob/main/docs/README.md)
- [App login and staff-vault instructions](https://github.com/test3457890/CTFcosmolog/blob/main/docs/Access.md)
- [Player Guide](https://github.com/test3457890/CTFcosmolog/blob/main/Guides/Player%20Guide.md)
- [Help and developer contact](https://github.com/test3457890/CTFcosmolog/blob/main/SUPPORT.md)

## Recommended layouts

The primary setup is Parrot Security OS with Docker. Kali Linux with Docker is the alternative. Preinstall the browser, Wireshark/TShark, ExifTool, SQLite tools, and Autopsy/Sleuth Kit directly in the VM before student handoff. CosmoLog runs inside Docker in that VM. VirtualBox and Docker can be used together.

For competition, keep the Parrot/Kali Docker target on an organizer-controlled VM and give students separate analysis workstations. Giving away an all-in-one VM also gives access to its source and answers.

## Quick start on a prepared VM

Run CosmoLog in an isolated training VM or on a private event network you control. The supplied Docker Compose file publishes port 3000 on the VM. Keep the lab off public networks.

```sh
git clone https://github.com/test3457890/CTFcosmolog.git
cd CTFcosmolog
touch database.sqlite
docker-compose up -d
```

Open http://localhost:3000 inside the VM. App login: cyber_newbie / password123. This is not the Linux login or staff-vault passphrase. See Setup if Docker or Compose is missing.

## Questions and access

Use [Discussions](https://github.com/test3457890/CTFcosmolog/discussions) for general questions or the [setup-help form](https://github.com/test3457890/CTFcosmolog/issues/new?template=setup-help.yml) for installation help. Never post flags, private passcodes, unlock keys, tokens, or staff documents. Request organizer authorization through an established private channel.
