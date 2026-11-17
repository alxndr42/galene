## About this fork

The `patches` branch in this fork collects improvements that have not been
merged upstream:

- [Improved device switches](https://github.com/alxndr42/galene/compare/master...alxndr42:galene:device-switches)
  - Before login:  
    ![Device switch in the login form](docs/device-switch-login.png)
  - After login:  
    ![Device switch after logging in](docs/device-switch-connected.png)
- [Outbound activity detection](https://github.com/alxndr42/galene/compare/master...alxndr42:galene:outbound-activity)
  - Activity detection for the local microphone.
  - Works in Chromium and Firefox 162 or later.
- [Global user identities for password authentication](https://github.com/alxndr42/galene/compare/master...alxndr42:galene:global-users)
  - Allows global user identities in addition to group-level ones.
  - The `-group` argument for `galenectl` is optional in many cases.
  - The Web UI is able to change global and group-level passwords.
  - Permissions are still defined at the group level.
  - Example:  
    ```bash
    galenectl create-user -user foo
    galenectl set-password -user foo
    galenectl create-group -group bar
    galenectl create-user -group bar -user foo -permissions op
    ```

Please note:

- The commits in this branch will change frequently, due to rebasing on upstream.
- Report any issues related to the above changes in this fork, *not* upstream.

---

# The Galene videoconferencing system

Galene is a fully-featured videoconferencing system that is easy to deploy
and requires very moderate server resources.  It is described at
<https://galene.org>.

## Quick start

```sh
git clone https://github.com/jech/galene
cd galene
CGO_ENABLED=0 go build -ldflags='-s -w'
mkdir groups
echo '{"users": {"vimes": {"password":"sybil", "permissions":"op"}}}' > groups/night-watch.json
./galene &
```

Point your browser at <https://localhost:8443/group/night-watch/>, ignore
the unknown certificate warning, and log in with username *vimes* and
password *sybil*.

For full installation instructions, please see the file [galene-install.md][1]
in this directory.

## Documentation

  * [galene-install.md][1]: full installation instructions
  * [galene.md][2]: usage and administration;
  * [galene-client.md][3]: writing clients;
  * [galene-protocol.md][4]: the client protocol;
  * [galene-api.md][5]: Galene's administrative API.
  
## Contributing

In order to contribute to Galene, you may:

  * send patches to [the Galene mailing list][6] by sending mail to
    <galene@lists.galene.org>;
  * submit pull requests on GitHub.

For general discussion, please use the [Galene mailing list][6] (feel free
to send mail without subscribing).  Please do not use Github for general
discussion.

## Further information

Galène's web page is at <https://galene.org>.

Answers to common questions and issues are at <https://galene.org/faq.html>.


-- Juliusz Chroboczek <https://www.irif.fr/~jch/>

[1]: <galene-install.md>
[2]: <galene.md>
[3]: <galene-client.md>
[4]: <galene-protocol.md>
[5]: <galene-api.md>
[6]: <https://lists.galene.org/>
