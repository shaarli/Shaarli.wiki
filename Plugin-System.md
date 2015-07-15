## Developper API

### What can I do with plugins?

The plugin system let you:

  * insert content into specific places across templates.
  * alter data before templates rendering.
  * alter data before saving new links.

### How can I create a plugin for Shaarli?

First, chose a plugin name, such as `demo_plugin`.

Under `plugin` folder, create a folder named with your plugin name. Then create a <plugin_name>.php file in that folder.

You should have the following tree view:

```
| index.php
| plugins/
|---| demo_plugin/
|   |---| demo_plugin.php
```

### Understanding hooks

A plugin is a set of functions. Each function will be triggered by the plugin system at certain point in Shaarli execution.

These functions need to be named with this pattern:

```
hook_<plugin_name>_<hook_name>
```

For exemple, if my plugin want to add data to the header, this function is needed:

    hook_demo_plugin_render_header()

If this function is declared, and the plugin enabled, it will be called every time Shaarli is rendering the header.

### Plugin's data

#### Parameters

Every hook function has a `$data` parameter. Its content differs for each hooks.

**This parameter needs to be returned every time**, otherwise data is lost.

    return $data;

#### Filling templates placeholder

#### Data manipulation

### It's not working!

Use `demo_plugin` as a functional example. It covers most of the plugin system features.

If it's still not working, please [open an issue](https://github.com/shaarli/Shaarli/issues/new).

### Hooks

#### render_header

##### Data

##### Template placeholders

#### render_includes

##### Data

##### Template placeholders

#### render_footer

##### Data

##### Template placeholders

#### render_linklist

##### Data

##### Template placeholders

#### render_editlink

##### Data

##### Template placeholders

#### render_tools

##### Data

##### Template placeholders

#### render_picwall

##### Data

##### Template placeholders

#### render_tagcloud

##### Data

##### Template placeholders

#### render_daily

##### Data

##### Template placeholders

#### savelink

##### Data
