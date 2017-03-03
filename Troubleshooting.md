## What self-help tools are available to me?
In general there are two ways errors will be reported to you.  They both contain the same information, a log of the output of the build process.

1. Via email.  When a build error is detected, a copy of the build log will be emailed to the email address(es) of the person who submitted the commit and the person who pushed the commit to the server.  This may fail if the supplied email addresses are invalid or non-functional.  Note that it may go to your personal email address and/or your NIST email address.
1. If the site has been successfully published at any time in the past, you should be able to view the most recent build report by visiting (for example for a repository named REPO) https://pages.nist.gov/REPO/build.log

## My site didn't publish after I completed configuration, what now?
The initial creation of a new site has been somewhat fragile and it would be best to ask us to help you debug it.  Email pages@nist.gov for assistance.

## It didn't work. Can I test against GitHub Pages?
By policy: no.

## How can I develop my site without publishing every little update?
You can install Jekyll (http://jekyllrb.com) on your workstation and build your site locally before committing changes to the repo.  Note that if you do this you will probably want to add `_site` to your `.gitignore` file.  (Usually you would not want to put the generated site contents under git version control since it can and will be regenerated.)

Running `jekyll serve` in the root of your local repository will start a local web server process on your workstation, usually on port 4000.  Open a browser window and go to https://localhost:4000/REPO/ (note the trailing slash!).

## Any required `_config.yml` settings?
To get the paths to work right on pages.nist.gov I recommend at a minimum:

```yaml
baseurl: "/REPO"
```

That's not strictly needed if you have a single page site for example.