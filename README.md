# tkutcher 👋

- 🙋‍♂️ Tim Kutcher
- 🧑‍💻 Software Engineer
- 💼 [DICORP, Inc.](https://dicorp.com) | Chief Technology & Security Officer
- 🐦 Johns Hopkins Computer Science '19
- 🌐 [https://tkutcher.com](https://tkutcher.com)
- 📫 [tkutcher@outlook.com](mailto:tkutcher@outlook.com)

<div align="center">
  <a href="https://gitlab.com/tkutcher">
    <img src="https://img.shields.io/static/v1?label=GitLab&message=@tkutcher&logo=gitlab&labelColor=292961&color=4a4a4a&link=https://gitlab.com/tkutcher&style=for-the-badge" alt="gitlab" />
  </a>
  
  <a href="https://github.com/tkutcher">
    <img src="https://img.shields.io/static/v1?label=GitHub&message=@tkutcher&logo=github&color=4a4a4a&link=https://github.com/tkutcher&labelColor=2fc453&style=for-the-badge" alt="github" />
  </a>
</div>

<div align="center">
  <a href="https://www.linkedin.com/in/tim-kutcher-a7831416a/">
    <img src="https://img.shields.io/static/v1?label=&labelColor=404040&message=LinkedIn&logo=linkedin&color=0077b5&link=https://www.linkedin.com/in/tim-kutcher-a7831416a/&style=for-the-badge" alt="linkedin" />
  </a>

  <a href="https://twitter.com/tkutcher_">
  <img src="https://img.shields.io/static/v1?label=&labelColor=404040&message=@tkutcher_&logo=twitter&color=00acee&logoColor=00acee&link=https://twitter.com/tkutcher_&style=for-the-badge" alt="twitter" />
  </a>

  <a href="https://www.instagram.com/tkutcher_">
    <img src="https://img.shields.io/static/v1?label=&labelColor=E1306C&message=@tkutcher_&logo=instagram&color=404040&link=https://www.instagram.com/tkutcher_/&logoColor=ffffff&style=for-the-badge" alt="instagram" />
  </a>
  
  
  <a href="https://medium.com/@tkutcher">
  <img src="https://img.shields.io/static/v1?label=&labelColor=000000&message=@tkutcher&logo=medium&color=404040&logoColor=white&link=https://medium.com/@tkutcher&style=for-the-badge" alt="medium" />
  </a>
</div>

---
### Top Software Skills

<div align="center">
<a href="https://python.org">
    <img src="https://img.shields.io/badge/%20-Python-4B8BBE?logo=python&labelColor=FFE873" alt="Python">
</a>
  
<a href="https://angular.io/">
    <img src="https://img.shields.io/badge/%20-Angular-de0031?logo=angular&labelColor=126cc8" alt="Angular">
</a>

<a href="https://www.typescriptlang.org/">
    <img src="https://img.shields.io/badge/%20-TypeScript-303030?logo=typescript&labelColor=E0E0E0" alt="TypeScript">
</a>

<a href="https://sass-lang.com/">
    <img src="https://img.shields.io/badge/%20-Sass-cf649a?logo=sass&labelColor=F5F5F5" alt="Sass">
</a>
 
<a href="https://www.oracle.com/java/">
    <img src="https://img.shields.io/badge/%20-Java-393631?logo=java&labelColor=393631" alt="Java">
</a>
  
</div>
  
<div align="center">
  
  
<a href="https://www.docker.com/">
    <img src="https://img.shields.io/badge/%20-Docker-2397ec?logo=docker&labelColor=393631" alt="Docker">
</a>

<a href="https://pytest.org/">
    <img src="https://img.shields.io/badge/%20-Pytest-c9d329?logo=pytest&labelColor=393631" alt="Pytest">
</a>
  
<a href="https://www.cypress.io/">
    <img src="https://img.shields.io/badge/%20-Cypress-09c28e?logo=cypress&labelColor=393631" alt="Cypress">
</a>
  
<a href="https://www.mongodb.com/">
    <img src="https://img.shields.io/badge/%20-MongoDB-12a952?logo=mongodb&labelColor=393631" alt="MongoDB">
</a>
  
  
<a href="https://www.jenkins.io/">
    <img src="https://img.shields.io/badge/%20-Jenkins-4a5667?logo=jenkins&labelColor=F5F5F5" alt="Jenkins">
</a>
  
<a href="https://gitlab.com">
    <img src="https://img.shields.io/static/v1?label=&message=GitLab%20CI&logo=gitlab&color=4a4a4a&link=https://gitlab.com&labelColor=292961" alt="gitlab" />
</a>
  
  
</div>


----

### Resources
- [Unix run commands](rc/)
- [Public SSH Keys](keys/)
- [Gitignore templates](ignores/)
- [Linting configuration templates](linting/)

----

### Shell Setup

This repo includes a shell configuration system for setting up a new machine.

**Quick start:**

```zsh
# 1. Clone the repo
git clone https://github.com/tkutcher/tkutcher ~/TK/github/tkutcher

# 2. Edit ~/.tkrc.json to configure your machine (created on first run)
zsh ~/TK/github/tkutcher/install.zsh

# 3. Optionally add the p10k instant prompt at the top of ~/.zshrc (before the TK_RC block):
#    if [[ -r "${XDG_CACHE_HOME:-$HOME/.cache}/p10k-instant-prompt-${(%):-%n}.zsh" ]]; then
#      source "${XDG_CACHE_HOME:-$HOME/.cache}/p10k-instant-prompt-${(%):-%n}.zsh"
#    fi
```

**[`tkrc.json`](tkrc.json)** is the template config — `install.zsh` scaffolds it to `~/.tkrc.json` on first run. Edit `~/.tkrc.json` per machine; it is not tracked by this repo.

`install.zsh` also installs the Powerlevel10k oh-my-zsh theme into `${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k` when it isn't already present.

| Property | Type | Description |
|---|---|---|
| `env` | object | Key/value pairs exported into the shell (`TK_LIB_DIR`, `TK_INBOX_DIR`, etc.) |
| `go2_targets` | object | Named directory shortcuts for the `go2` command |
| `source_files` | array | Ordered list of rc files (relative to repo root) to source in `~/.zshrc` |
| `include_vimrc` | boolean | If `true`, symlinks `~/.vimrc` to `rc/.vimrc` |

`install.zsh` is idempotent — re-running it updates the `BEGIN TK_RC / END TK_RC` block in `~/.zshrc` in place.
