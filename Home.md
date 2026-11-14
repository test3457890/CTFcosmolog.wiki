# CosmoLog documentation

Start here to download the lab, prepare a Linux VM, and follow Nova through 15 numbered challenges plus four optional side stories. Staff answers and vault passphrases are not published here.

## Setup and downloads

- [Download and setup guide](https://github.com/test3457890/CTFcosmolog/blob/main/docs/Setup.md)
- [Parrot, Kali, Ubuntu, and VirtualBox guide](https://github.com/test3457890/CTFcosmolog/blob/main/docs/Virtual%20Machine.md)
- [Documentation hub](https://github.com/test3457890/CTFcosmolog/blob/main/docs/README.md)
- [App login and staff-vault instructions](https://github.com/test3457890/CTFcosmolog/blob/main/docs/Access.md)
- [Player Guide](https://github.com/test3457890/CTFcosmolog/blob/main/Guides/Player%20Guide.md)
- [Help and developer contact](https://github.com/test3457890/CTFcosmolog/blob/main/SUPPORT.md)

## Recommended layouts

For personal practice, use a Parrot Security or Kali VM with Docker inside it. VirtualBox and Docker can be used together. Open the app in the guest browser.

For competition, keep the Docker target on an organizer-controlled VM and give students separate analysis workstations. Giving away an all-in-one VM also gives access to its source and answers.

## Quick start on a prepared VM

```sh
git clone https://github.com/test3457890/CTFcosmolog.git
cd CTFcosmolog
touch database.sqlite
docker-compose up -d
```

Open http://localhost:3000 inside the VM. App login: cyber_newbie / password123. This is not the Linux login or staff-vault passphrase. See Setup if Docker or Compose is missing.

## Questions and access

Use [Discussions](https://github.com/test3457890/CTFcosmolog/discussions) for general questions or the [setup-help form](https://github.com/test3457890/CTFcosmolog/issues/new?template=setup-help.yml) for installation help. Never post flags, private passcodes, unlock keys, tokens, or staff documents. Request organizer authorization through an established private channel.
