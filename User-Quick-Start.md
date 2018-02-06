## Requirement
We expect users to have basic knowledge of the following:

* Markdown
* HTML & CSS
* NPM (Node.js)
* Command-line Environment

## Installation

`MarkBind` can be installed using NPM.

[v1.4.3](https://github.com/MarkBind/markbind-cli/releases/tag/v1.4.3) and above: Node.js with version 8.0 or higher is required.  
v1.4.2: We recommend users to use Node.js with version 6.5 or higher.

You can run:

```
$ npm install -g markbind-cli
```

to install the `MarkBind` on your system.

After installation, you can run

```
$ markbind
```

to ensure `MarkBind` is successfully installed on your system.

![](http://i.imgur.com/UPtYiUv.png)

You can add the help flag (`--help`) to any command to show the help screen.

## Start Site Development
### Create a new site with MarkBind
MarkBind can setup a boilerplate site in the current directory:

```
$ markbind init
```

If you wish to create the site into a new directory, you can do so by running `markbind init ./directory`

After running `init`, two files will be created for you: `index.md` and `site.json`. `index.md` is where you can start writing your contents (and will be rendered as `index.html` later), and `site.json` is the configuration file used for MarkBind to build your website correctly. **A valid `site.json` file is required to build a MarkBind-driven site**.

You may refer to the [[site configuration doc | Site-Configuration]] for more details about how you can configure the `site.json`.

### Authoring your contents.
Read more about content authoring [[here|Content-Authoring]].

### Preview and serve your site using:
After authoring your contents, you can run

```
$ markbind serve
```

to open a live preview for your generated site.

MarkBind will generate the site in a folder named `_site` in the current directory. 

Live reload is enabled to regenerate the site for changes, so you could see the immediate rendering result after you modify the source files.

| Options | Description |
|----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `-p`, `--port <port>` | The port used for serving your website. |
| --no-open | Don't open browser automatically. |


### Build the static site

When you are ready to deploy your website, you can run

```
$ markbind build
```

to build a static website.	

By default, MarkBind will generate the site to the folder named `_site` in the current directory, with current directory as the root directory. You can change them using 

```
$ markbind build ./rootFolder ./outputFolder
```

### Deploy the generated site

MarkBind allows you to easily deploy your generated website to Github Pages. You must first set up the working directory as a Github repo.

```
$ markbind deploy
```

By default, it will try to push everything in the generated site (default dir: `_site`) to the `gh-pages` branch of the current git working directory's remote repo.

There are also two useful commands, *include* and *render* that could help you handle ad-hoc including/rendering work. You may also use it for debug purpose as well. [[Doc|Command:-include-and-render]].

More details of deployment setting could be found in [[deployment page|Github-Pages-Deployment]].