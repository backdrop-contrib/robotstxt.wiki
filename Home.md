Welcome to the robotstxt wiki!

## Frequently Asked Questions

### Can I block AI bots with robots.txt?

Check out the [ai.robots.txt project](https://github.com/ai-robots-txt/ai.robots.txt) for some inspiration. 

### Can this module work if I have clean URLs disabled?

Yes it can! In the .htaccess file of your Backdrop's root directory, add the
following two lines to the mod_rewrite section, immediately after the line that
says "RewriteEngine on":

```
    # Add redirection for the robots.txt path for use with the RobotsTxt module.
    RewriteRule ^(robots.txt)$ index.php?q=$1
```

### How can I install the module with custom default robots.txt?

The module allows adding a default.robots.txt to the defaults folder.

1. Remove the robots.txt from site root.
2. Save your custom robots.txt to "/sites/default/default.robots.txt"
3. Run the module installation.
