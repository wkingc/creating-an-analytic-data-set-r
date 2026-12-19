# Overview

This is the code used to create the tutorial at <a href="https://www.kingcopeland.com/creating-an-analytic-data-set-r/" target="_blank">https://www.kingcopeland.com/creating-an-analytic-data-set-r/</a>.

## Work in VS Code

1. Start Docker and install the [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) in VS Code.
2. Open this repository in VS Code and run **Dev Containers: Reopen in Container** from the Command Palette. The first setup can take several minutes while R 4.6.2 restores packages from `renv.lock`. Docker caches the packages across rebuilds.
3. Open the **Codex** panel and sign in with your ChatGPT account.
4. Right-click `index.html` or another HTML file in Explorer and select **Show Preview** to view it inside VS Code with Live Preview.

After editing `creating_an_analytic_data_set_r.qmd`, run `sh render.sh` in the container terminal to regenerate `index.html`.
