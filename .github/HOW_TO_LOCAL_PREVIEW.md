# Preview the site locally on Windows

## One-time setup

1. Install a **Ruby 3.3.x + Devkit (x64)** build from [RubyInstaller](https://rubyinstaller.org/downloads/). Install it in its own folder, such as `C:\Ruby33-x64`; keep Ruby 4 installed if you use it for other projects.
2. When prompted at the end of installation, run `ridk install` and select **MSYS2 and MINGW development toolchain**.
3. If Bundler is not available after installation, open a new PowerShell window and run:

   ```powershell
   gem install bundler
   ```

## Each time you want to preview

Open the repository in VS Code and choose **Terminal > New Terminal**. In the PowerShell terminal, select Ruby 3.3 for this session (change the path if you installed Ruby elsewhere):

```powershell
$env:Path = "C:\Ruby33-x64\bin;" + $env:Path
ruby -v
```

Confirm the output reports Ruby 3.3.x. Then install any missing project dependencies and start Jekyll:

```powershell
bundle install
bundle exec jekyll serve --livereload
```

Open [http://127.0.0.1:4000/](http://127.0.0.1:4000/) in your browser. Jekyll rebuilds the site when files change; livereload refreshes the browser. Press **Ctrl+C** in the terminal to stop the server.

The `Gemfile.lock` records the dependency versions for this project. `bundle install` uses those versions; run `bundle update github-pages` only when you intentionally want to update the GitHub Pages/Jekyll dependencies.
