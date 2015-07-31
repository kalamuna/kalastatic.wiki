This article covers the steps in order to achieve deployment for your KalaStatic project.

### Local Deployment

#### Usage

To deploy the project locally according to current configurations, run:

`npm run deploy`

#### Configuration

1. Open up your `package.json` file
1. Configure `"deploy"` to represent your deployment git repository. This could be your Pantheon remote.
1. Configure `"branch"` to represent the default branch to deploy to. `master`, for example.
1. Ensure [`grunt-build-control`](https://github.com/robwierzbowski/grunt-build-control) is installed
1. Open up `Gruntfile.js`, and configure the [`buildcontrol` task](https://github.com/robwierzbowski/grunt-build-control#buildcontrol-task) to suite your needs
1. Test locally by using `npm run deploy`
1. For [continuous deployment](https://en.wikipedia.org/wiki/Continuous_delivery), go through Travis set up below

## Travis Deployment

If configured correctly to use [Travis CI](https://travis-ci.org/), **any commit to master** (including from outside services like Prose.io/Prismic) will trigger a build on Travis. Successful builds to MASTER will result in a commit by the [Kala Commit Bot](https://github.com/kalacommitbot) to the upstream hosting target.

Travis also takes care of generating the styleguide resources, CSS generation, and the actual static site in the ``build`` directory.

Public projects should build to https://travis-ci.org
and private builds to https://magnum.travis-ci.com

### Travis key sharing

Follow instructions from Travis-CI on using the RSA key from the github user account:
- http://docs.travis-ci.com/user/travis-pro

Travis works differently for public and private repos. 

We'll need to deal with this and document it here.

Most commonly we will be forking the public repo to a private space, but that private repo may become public at some time, or may start out public too.

#### Private Repos

1. Configure the repository variables as needed
2. Head over to https://magnum.travis-ci.com
3. Find the repository, or add it
4. Upload the Private SSH key into Travis

#### Public Repos

TODO

### Pantheon hosting connection

Travis/Pantheon integration requires an RSA key that at least has read access to your GitHub repo and write access to Pantheon's git repo. On the Pantheon side, you will need to add the kalacommitbot user to the team on the upstream target

![Pantheon team](https://www.evernote.com/shard/s195/sh/8e23fb60-093c-4b99-959f-1df7c4a9b497/2d1afd2e97f7f54a6cd9d50d1cc96da0/deep/0/Pantheon-Dashboard.png)
