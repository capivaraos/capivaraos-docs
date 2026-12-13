# How to contribute

CapivaraOS is an open source project and all help is welcome.

## Documentation

This documentation lives in the [capivaraos-docs](https://github.com/capivaraos/capivaraos-docs) repository. To propose a fix or a new page:

1. Fork the repository
2. Edit or create a Markdown file in `docs/en/`
3. Open a Pull Request

## Preview locally

If you want to preview your documentation changes locally, you can run the local server using one of the following methods:

**Option 1: Using `uv` (Recommended, fast)**

```bash
uvx --with mkdocs-material mkdocs serve
```

**Option 2: Using a virtual environment + `pip`**

If you don't have `uv` installed, you can use a Python virtual environment:

```bash
python -m venv venv
source venv/bin/activate  # Windows users: use venv\Scripts\activate
pip install mkdocs-material
mkdocs serve
```

Once started, open `http://127.0.0.1:8000` in your browser to preview the site.

## Testing

Download an ISO, install it on a real machine or VM, and report what you find. Issues can be reported on the [forum](https://capivaraos.discourse.group/) or by opening a GitHub issue.

## Reviews

A review on [SourceForge](https://sourceforge.net/projects/capivaraos/) helps other users discover the project and gives visibility to the community's work.

## Social media

Share, comment, show your setup. Find us on [Instagram](https://www.instagram.com/capivaraos/), [X](https://x.com/CapivaraOS) and [YouTube](https://www.youtube.com/@Capivara-OS).
