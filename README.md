# vaultex

CLI tool for exporting, importing and auditing HashiCorp Vault secrets, policies and auth methods

## Setup

Clone the repo and install hooks:

```bash
git clone https://github.com/your-org/vaultex.git
cd vaultex
make install
```

or for MacOS use:

```bash
brew install pre-commit
pre-commit --version
pre-commit install --install-hooks
```

To check the code or commit message locally, use:
`pre-commit run --all-files`
