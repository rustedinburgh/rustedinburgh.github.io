# Local preview

Run from the repository root with **Zola 0.19.2**, the version pinned in `.github/workflows/zola.yml`. Zola 0.22 rejects this site's `markdown.highlight_code` setting.

If 0.19.2 is not installed, use a temporary Linux x86_64 binary:

```sh
preview_dir=$(mktemp -d)
curl -fL https://github.com/getzola/zola/releases/download/v0.19.2/zola-v0.19.2-x86_64-unknown-linux-gnu.tar.gz -o "$preview_dir/zola.tar.gz"
tar -xzf "$preview_dir/zola.tar.gz" -C "$preview_dir"
"$preview_dir/zola" serve
```

Open http://127.0.0.1:1111/. Stop the server with Ctrl+C. For a build check, run `"$preview_dir/zola" build --output-dir "$preview_dir/site"`.
