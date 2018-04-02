## Requirement
We expect contributors for *MarkBind* have the following knowledges:

* JavaScript (ES6)
* Node.js (LTS or higher)
* HTML & CSS
* Markdown
* Command-line interface application

## Environment

The *MarkBind* project should be developed with Node.js version 8.0 or higher.

We recommend you to use WebStorm for better development experience.

Use JS ES6 features if possible for better performance. e.g. Promise instead of callback.

## Project Structure
*MarkBind* project consists of three repos:

* [MarkBind core library](https://github.com/MarkBind/markbind): the library that resolves the content include path, and the rendering of markdown contents.

  Stack used: *Node.js*

* [MarkBind command-line interface](https://github.com/MarkBind/markbind-cli): the CLI application that accepts commands from users and use core library to parse and generate web pages.

  Stack used: *Node.js*

* [VueStrap library (forked version modified for MarkBind)](https://github.com/MarkBind/vue-strap): the UI components library used in *MarkBind* project. Users could use it in their contents to create complex and interactive structure.

  Stack used: *Vue.js*

### MarkBind Core Library
The core library parse the given markdown file, process all the content include, and render all markdown code into HTML so that it could be displayed in browser.

All the core logic resides inside the `lib/parser.js` file. It exposed two important APIs: **include** and **render**.

*Include* and *render* will first parse the given file as a DOM tree, then recursively visit every node to check if it needs special handling.

In include stage, it will check if the node will include new contents (for example, if it is an "include" tag (`<include>`), then load the file/content to be included into the current working context. For the new content included, the include step will be run through recursively until all the content to be included are resolved and loaded.

Render is similar process to include, but it will render the content recursively to ensure all markdown are converted to HTML.

MarkBind uses [Markdown-It](https://github.com/markdown-it/markdown-it) to do the markdown parsing and rendering. There are also several customized Markdown-it plugins used in MarkBind, which is located inside the `lib/markdown-it/` directory.

### MarkBind CLI
The CLI application handles the site generation logic. It contains the command handling logic, as well as the site and page models.

The site generation logic is as followed:

1. Read the project's `site.json` file to collect all pages that will be generated.
2. Create a site model, where the site's root path is where `site.json` is located. The site model knows all the pages it contains, as well as the static resources. Static resources, such as stylesheets and JavaScript libraries, will be scanned and filtered, and then copy to the generated site folder (`_site/`).
3. The site model will create different page models, and each page model will generate a HTML page file to designated file location by calling MarkBind core library's include and render API.

The generated page is rendered using [EJS](https://github.com/mde/ejs) and [nunjucks](https://mozilla.github.io/nunjucks/), and the page template could be found at `lib/template/page.ejs`.

Static assets of MarkBind, such as libraries and stylesheets, are located at `asset/` folder. They will be copied to the generated site  and used in the generated pages. For each version update of VueStrap, copied the built library file to overwrite the `asset/js/vue-strap.min.js`.

The CLI program is built using [commander.js](https://github.com/tj/commander.js/).

The auto deployment library used is [gh-pages](https://github.com/tschaub/gh-pages).

### VueStrap

The VueStrap library is [Bootstrap](getbootstrap.com/components/) components rewriting in [Vue.js](vuejs.org). We forked it from the original repo, and changed it based on our needs for educational websites.

You can find more information at the [VueStrap repo](https://github.com/MarkBind/vue-strap).

## Development Process

### Development

1. Fork and clone the repo.

   We recommend that during your local development, clone both core library and the CLI repo to your system. And change the `require` statement for the core library in CLI to your local core library path.

   For example, in `index.js` of `markbind-cli`, change `const MarkBind = require('markbind');` to `const MarkBind = require('../path/to/markbind');`. In this way, your changes to the core library will be reflected in your CLI program immediately.

2. In the folder of your cloned repos, run

	```
	$ npm install
	```

  to install the project dependencies.

3. To make sure you are using the cloned CLI program in your own terminal/console, in the cloned CLI repo, run

	```
	$ npm link
	```

  to bind the local markbind CLI program to the cloned development version.

4. Now you can start making changes.

### Testing

Our test script does the following:

1. Lints the code for any code and style errors using ESLint
1. Builds a test site found in `test/test_site`
1. Compares the HTML files generated with the HTML files in `test/test_site/expected`

#### Running tests

To execute the tests, simply run:

For Unix:
```
$ npm run test
```

For Windows users:
```
$ npm run testwin
```

#### Updating Tests

When adding new features, updating existing features or fixing bugs, we will have to update our expected site to reflect the changes.

##### Changes to existing features

Simply update the expected HTML files in `test/test_site/expected` to reflect the changes.

##### New features

Add new site content into the `test/test_site` folder which accounts for the new feature. Ensure that the new content is included in the test site so that your feature will be tested when `markbind build` is run on the test site. Additionally, remember to update the expected HTML files in `test/test_site/expected`.

### Using ESLint

Our projects follow a [coding standard](https://github.com/oss-generic/process/blob/master/docs/CodingStandards.adoc). Using a linter will help check and fix some of the code style errors in your code. It will save time for both you and your code reviewer. The linting tool we use is [ESLint](https://eslint.org/). Here is [gist](https://gist.github.com/nicholaschuayunzhi/bfe53dbb5f1a0f02d545d55956f9ab7e) with explanation the eslint rules chosen in markbind-cli.

#### Installation
Install developer dependencies (ESLint, related plugins) in your cloned markbind and markbind-cli repositories.
```
$ npm install --only=dev
```
#### Lint your code

Before making a commit/pull request, we highly recommend to lint your code.

To lint a specific file, go to the root directory of the cloned repo and run
```
$ ./node_modules/.bin/eslint path/to/specificfile.js
```
To lint all files, run
```
$ ./node_modules/.bin/eslint .
```

You can add the `--fix` flag to correct any fixable style errors.
```
$ ./node_modules/.bin/eslint . --fix
```

#### Integration with Editors
ESLint has [integrations with popular editors](https://eslint.org/docs/user-guide/integrations). They offer features such as fix errors on save which will make developement more convenient.

### Publishing a new version

When you are ready to release a new version, run

```
$ npm version [<newversion>]
```

to create a new version, where the `newversion` argument should be a valid semver string (one of patch, minor, major, prepatch, preminor, premajor, prerelease).

After that, run

```
$ npm publish
```

to publish it to the NPM repository.

**NOTICE**: when you made changes to markbind core library and wish to use them in the next release of CLI program, don't forget to update the new version of the core library in the `package.json` of the CLI project.
