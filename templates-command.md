Provides a push and pull workflow for your email templates. 
This lets you store your templates in version control and push to Postmark via a CI/CD pipeline.

**⚠️ Before you get started**, make sure that all of your templates have an alias. 
Check out our [help doc](https://postmarkapp.com/support/article/1117-how-do-i-use-a-template-alias) for more info.

Authentication is done by [server token](https://github.com/wildbit/postmark-cli/wiki/Authentication).

### pull _&lt;output directory&gt;_ [options]

Download templates from a Postmark server to your local file system.

```bash
$ postmark templates pull ~/Desktop/my_templates

# Options
--overwrite, -o  Overwrite templates if they already exist
                                                    [boolean] [default: false]
```

Here’s an example of the directory structure that is downloaded:

```bash
my_templates
├── password_reset
│   ├── content.html
│   ├── content.txt
│   └── meta.json
└── welcome
    ├── content.html
    └── meta.json
```

Each template is stored in its own subdirectory with the HTML and text content, and metadata. The metadata contains the template’s name, subject, and alias.

**⚠️ Note:** If you update the template alias in `meta.json`, be sure to rename the template’s directory so it matches. This prevents conflicts down the line when pulling templates.

### push _&lt;templates directory&gt;_ [options]

Pushes templates from the local file system to a Postmark server.

```bash
$ postmark templates push ~/Desktop/my_templates

# Options
--force, -f  Disable confirmation before pushing templates           [boolean]
```

By default, you will be asked to confirm your changes before pushing your templates.

<img src="https://raw.githubusercontent.com/wildbit/postmark-cli/master/media/push-confirm.png" width="100%" style="max-width: 930px;">

You can force push templates which disables the confirmation by including the `-f` flag.

```bash
$ postmark templates push ~/Desktop/my_templates -f
```