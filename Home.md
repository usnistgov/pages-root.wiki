# Using pages.nist.gov (for NIST staff)

## What is Pages?
The NIST Pages service (pages.nist.gov) is an approximation of the service provided by GitHub Pages (github.io).  GitHub Pages does not conform to various federal government and NIST-specific IT security policies; in particular it does not require https access, and the information is not provided from a nist.gov DNS domain or SSL certificate among other things.

GitHub Pages and NIST Pages both provide automatic web publishing of static content hosted in a specific branch of your GitHub repository.  Whenever you push a commit to that branch the corresponding web content will be automatically and immediately updated.

Both services use [Jekyll](http://jekyllrb.com) as a templating preprocessor to make it easy to generate consistently themed and formatted web pages.

NIST Pages is a best-effort approximation of the GitHub Pages functionality.  It is a fork of the [18F pages-server](https://github.com/18f/pages-server) code base that has been extended with new features and customized for NIST's use cases over time.

## Can I publish my stuff on pages.nist.gov?
If you and your repo are part of the `USNISTGOV` organization on GitHub and your repository is public then technically yes it can be published on pages.nist.gov, however you must first obtain approval from your laboratory's Information Coordinator (IC) to validate that you have an acceptable use case, that your information is releasable, and that your site conforms to NIST public web site branding requirements (headers, etc.) and policies.

If you are not yet a GitHub `USNISTGOV` organization member, please first see https://github.nist.gov/ for the Rules of Behavior form that must be filled out and submitted, and further instructions.

