You can modify the script install-plugins.sh (https://github.com/ellakcy/wordpressWithPlugins/blob/master/install-plugins.sh) using wp-cli in order to achieve the desired result.

A recomended on the file entry us if you want to install or update a plugin is:

```bash
if [ $(${COMMAND} plugin is-installed ^plugin_name^) ]; then
  ${COMMAND} plugin update ^plugin_name^ --activate
else
  ${COMMAND} plugin install ^plugin_name^ --activate
fi
```

For removing one the recommended way is:

```bash
if [ $(${COMMAND} plugin is-installed ^plugin name^) ]; then
  ${COMMAND} plugin delete ^plugin name^
fi
```
For convenience you can use the ${COMMAND} variables instead of wp-cli command directly. That will save you time to create the command, as you can see ${COMMAND} has the 'wp --allow-root --path=/var/www/html' value.

After modifying the install-plugins.sh you can rebuild the docker image as seen on [README.md](https://github.com/ellakcy/wordpress-with-plugins/blob/master/Readme.md).
 
For more info about wp-cli you find out at: http://wp-cli.org/commands/
