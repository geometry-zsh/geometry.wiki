[geometry](https://github.com/frmendes/geometry/) has some awesome plugins, we invite you to contribute by

* [Creating an issue](https://github.com/frmendes/geometry/issues/new) with your plugin ideas
* Making a new plugin with [the plugin docs](https://github.com/frmendes/geometry/blob/master/plugins/README.md)
* [Adding your plugin](https://github.com/frmendes/geometry/wiki/Plugins/_edit) to this list
* [Sending a pull request](https://github.com/frmendes/geometry/compare) to include your plugin in the main repos

## Installing

Installation instructions for custom plugins is as follows, unless specified in their respective `README.md`s:

### Manual

- Clone custom plugin

      git clone <custom plugin repository>

- Source plugin

      # source /path/to/geometry/geometry.zsh # Remember to source geometry first
      source /path/to/custom-plugin-clone/plugin.zsh

### Using oh-my-zsh

Once geometry theme is installed with oh-my-zsh (see [install instructions](https://github.com/geometry-zsh/geometry#install-using-oh-my-zsh)).

You'll only need to source the plugin:

    source /path/to/custom-plugin-clone/plugin.zsh


### Plugin manager

It may very depending on each plugin manager but same as with Manual install the plugin must be loaded _after_ geometry.

#### Install using antigen

     antigen theme geometry-zsh/geometry
     antigen bundle geometry-custom/plugin

#### Install using zplug

     zplug "geometry-zsh/geometry"
     zplug "geometry-custom/plugin"

## Plugins

### [dir-info-prompt](https://github.com/desyncr/geometry-dir-info-prompt)

![dir-info-prompt screenshot](https://raw.githubusercontent.com/desyncr/geometry-dir-info-prompt/master/screenshot.png)

### [pretty-git](https://github.com/desyncr/geometry-pretty-git)

![pretty-git](https://github.com/desyncr/geometry-pretty-git/raw/master/screenshot.png)

### [hydrate](https://github.com/jedahan/geometry-hydrate)

![hydrate screenshot](https://raw.githubusercontent.com/jedahan/geometry-hydrate/master/hydrate.png)

### [host_info](https://github.com/Fuzen-py/GeometryHostInfo)

![screen shot 2018-01-08 at 12 44 21 pm](https://user-images.githubusercontent.com/1857707/34678417-d98343ec-f471-11e7-8e4d-4535f34f43ab.png)

### [datetime](https://github.com/desyncr/geometry-datetime)

![](https://raw.githubusercontent.com/desyncr/geometry-datetime/master/screenshot.png)

### [npm-package-version](https://github.com/drager/geometry-npm-package-version)

![npm-package-version screenshot](https://user-images.githubusercontent.com/1957563/46541451-57f6d080-c8bc-11e8-98fc-a1587e966d3a.png)

### [rust-version](https://github.com/drager/geometry-rust-version)

![rust-version screenshot](https://user-images.githubusercontent.com/1957563/46542221-2ed73f80-c8be-11e8-9c49-3bbc57b0ec73.png)