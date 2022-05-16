### Q: I'm seeing a 404 page, or an outdated report from a previous commit.

**Answer:**

Try the following:
- View the report in an incognito tab.
- The newly generated report is probably still being deployed to GitHub Pages. To check, head over to this [page](https://github.com/woocommerce/woocommerce-test-reports/actions/workflows/pages/pages-build-deployment) and see if there are any `pages build and deployment` workflows still running. Wait for them to finish, and then view the report once again.
