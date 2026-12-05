# Leuven Theme for VS Code

This is a port of the [emacs-leuven-theme](https://github.com/fniessen/emacs-leuven-theme) for VS Code.

This repo also uses copies of demo files from [Shades of Purple](https://github.com/ahmadawais/shades-of-purple-vscode) for testing purpose.

Thanks to [Emacs](https://www.gnu.org/software/emacs/) community for all the awesome work!

## Publishing

Run the **Publish Extension** workflow manually with the release tag to publish.
It packages that tag once and shares the VSIX with independent VS Code Marketplace
and Open VSX jobs. A failure in either publishing job does not block the other;
use **Re-run failed jobs** to retry without republishing to the successful registry,
while the workflow artifact is still available.

Before using Marketplace publishing, configure a **Trusted Publishing** policy
for publisher `jymeng` on the [Marketplace publisher management page](https://marketplace.visualstudio.com/manage):
repository owner `jeremymeng`, repository `leuven-theme-vscode`, workflow `publish.yml`,
and leave **Environment** empty. The workflow uses OIDC and does not use `VSCE_PAT`;
Marketplace publishing will fail until this policy is configured.
Open VSX still requires the repository secret `OVSX_PAT`.

**Enjoy!**
