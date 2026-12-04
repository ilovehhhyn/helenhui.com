# helenhui.com mirror

This repo serves the site from [ilovehhhyn/helenhui](https://github.com/ilovehhhyn/helenhui) at
https://helenhui.com. It is temporary. Some networks block newly registered domains for about
30 days, so until 2027-01-05 both addresses serve the site and neither redirects:

- https://ilovehhhyn.github.io/helenhui/ is built from the source repo.
- https://helenhui.com is built by this repo.

Do not edit the site here. Push to the source repo. The workflow in
`.github/workflows/mirror.yml` checks the source repo every 15 minutes and deploys any new
commit, so helenhui.com can lag the source by up to about an hour when GitHub runs scheduled
jobs late. To deploy at once, run the workflow by hand from the Actions tab.

On 2027-01-05, `scripts/restore-custom-domain.sh` in the source repo moves helenhui.com back to
the source repo, which makes the github.io address redirect to helenhui.com again, and archives
this repo.
