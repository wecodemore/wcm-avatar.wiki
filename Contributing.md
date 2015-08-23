
We happily accept Pull Requests and reward them with contributor access!

Before adding a new issue or filing a Pull Request, please take a look 
at the [existing issues](../../issues) and [open _Pull Requests](../../pulls).

Please always open a new issue and _fork_ the plugin. Before starting
to work on code changes, please make sure that you check out a new branch
starting with `issue-`:

```sh
git checkout -b issue-9
```

Add as many commits as possible for your changes. When you write a commit
message, please…

 * use `feat`, `refactor`, `style`, `fix` or `docs` for the start of your msg
 * set the _topic_ into braces
 * write a meaningful message (can be multiple lines long)
 * add a hash `#` and the issue number to the message, so GitHub can refer it

Example:

```sh
git commit -m "fix(loader) Fix icon not appearing, see #9"
```

When you push to your remote repo, please push the `issue-` branch to
remote when sending your _Pull Request_. This allows us to check your
branch locally and in isolation before merging it back into `dev` and
finally into `master` and [tagging it for a new release](../../tags).

Thanks a bunch for contributing!