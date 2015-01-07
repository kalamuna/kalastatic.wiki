This page seeks to document the spaces where project and environmental configurations occur.

When a new site is spawned, certain elements require more persistent modification. Let's define these broadly as **configurations**. Some updated settings in the project once given life too can be referred to as **preferences**. 

In the code base, per-subsystem configurations occur. A longer term automation strategy would seek to acknowledge this project as an Application an provide a single configuration file to rule them all. 'Till then, we inventory.


## package.json
- sets the project name
- declares dependencies for packages installed via npm
-- to build the project content  and styleguide
-- to perform development tasks on the site
-- defines metalsmith plug-ins
- defines scripts executed via npm like _build_, _test_, and _styleguide

## bower.json
manages front-end dependencies

## metalsmith.json
configures variables for metalsmith and its plug-ins

- defines collections
- sets directory destinations for css+js output
- defines asset location


## .travis.yml 
> Variables in the .travis.yml are bound to a certain commit. Changing them requires a new commit, restarting an old build will use the old values. They will also be available automatically on forks of the repository.

_see http://docs.travis-ci.com/user/environment-variables/#Variables-in-the-.travis.yml for more info_ 

## travis-ci.sh
Configurations for Travis CI
- defines the location of the git repo

