# BrosBBQ

Business assets, website, and tools for BrosBBQ.

## Repository structure

- `BusinessCards/` - Business card designs and print assets
- `Stickers/` - Sticker designs and print assets
- `Website/` - Static website source
- `Photos/` - Photos used for branding and marketing
- `Menu/` - Menu designs and source files
- `PythonTools/` - Python utilities and automation tools

## Website publishing

The GitHub Actions workflow in `.github/workflows/pages.yml` publishes the
contents of `Website/` to GitHub Pages whenever changes are pushed to `main`.
It can also be started manually from the repository's Actions tab. The free
GitHub Pages plan requires a public repository.

After the first successful deployment, the site will be available at:

<https://dblackmon11-gif.github.io/brosbbq-project/>

## Local AI coding

Ollama runs models locally on your PC. The `qwen2.5-coder:7b` model is
configured in the local Continue extension settings for chat and code edits.
To run it from a terminal:

```powershell
ollama run qwen2.5-coder:7b
```

VS Code's built-in GitHub Copilot Chat can be used alongside Continue; sign
into GitHub in VS Code to use Copilot.
