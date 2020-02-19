_This is a WIP documentation about Datashare's Plugins, which are not supported with the current installers._

What if you want to integrate text translations to Datashare’s interface? Or make it display a tweet that you scraped with Twint? Or create a custom form to filter by country? Ask no more: there is plugin for that!

Since [version 5.6.0](https://github.com/ICIJ/datashare/releases/tag/5.6.0), Instead of modifying Datashare directly, you can now isolate your code with a specific set of features and then configure Datashare to use it. Each Datashare user could pick the plugins they need or want, and have a fully customized installation of our search platform.

<!-- TOC depthFrom:0 depthTo:2 withLinks:1 updateOnSave:1 orderedList:1 -->

1. [Plugins Directory](#plugins-directory)
2. [Create your first plugin](#create-your-first-plugin)

<!-- /TOC -->

## Plugins Directory

When starting, Datashare can received a `pluginsDir` option, pointing to your plugins' directory. For instance, here we start a one-liner Docker container with Datashare pointing to several volumes in your home dir. The one containing the plugins is called `~/Datashare/plugins`:

```
docker run -p 8080:8080 --name datashare --rm \
  -v ~/Datashare/data:/home/datashare/data \
  -v ~/Datashare/plugins:/home/datashare/plugins \
  -v ~/Datashare/store:/home/datashare/store \
  -v ~/Datashare/es:/home/datashare/es \
  icij/datashare:5.5.8 \
      --mode EMBEDDED \
      -d /home/datashare/data \
      --pluginsDir=/home/datashare/plugins \
      --dataSourceUrl="jdbc:sqlite://home/datashare/store/datashare.sqlite" \
      --queueType memory \
      --busType memory 
```

To inject plugins, Datashare will look for a Node-compatible module in `~/Datashare/plugins`. This way we can rely on NPM/Yarn to handle built packages. As described in [NPM documentation](https://docs.npmjs.com/about-packages-and-modules#about-modules), it can be:

```
* A folder with a package.json file containing a "main" field.
* A folder with an index.js file in it.
```

Datashare will read the content of each module in the plugins directory to automatically inject them in the user interface. The backend will serve the plugin files. The entrypoint of each plugin (usually the main property of [package.json](https://docs.npmjs.com/files/package.json)) is injected with a `<script>` tag, right before the closing `</body>` tag.

## Create your first plugin

In the plugins directory, create a `hello-world` directory with a single `index.js`:

```
mkdir ~/Datashare/plugins/hello-world
echo "console.log('Welcome to %s', core.config.get('app.name'))" > ~/Datashare/plugins/hello-world/index.js
```

Reload the page, open the console: et voilà :crystal_ball:! Easy, right?
