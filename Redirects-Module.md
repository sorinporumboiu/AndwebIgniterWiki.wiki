The Redirects module allows a management of redirects for URLs that require website bootstrap control.
Meaning that it doesn't work for files that are actually present on server.
/assets/file/whatever.pdf will not route through the application script but it will be served directly by the webserver.
To redirect these files, redirect rules must be added to the .htaccess file for Apache or webconfig file for Nginx web servers.

### CMS Interface

![Redirects CMS interface](http://appsweb.ro/github_wiki/redirects.png)

### Front end dependencies
The redirects are triggered by the SEO module hook that calls a method from the SEO module model.

#### Hook

`/application/hooks/SeoLoader.php`

This hook must have the following line in the intialize() method:

`$ci->seo_model->check_redirect($uri);`

The SEO Loader hook must be configured in `/application/config/hooks.php` file following Codeigniter rules.
![SEO Loader Hook config](http://appsweb.ro/github_wiki/seo_loader_hook_config.png)
