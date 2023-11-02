## Existing projects
- Test all changes locally (local dev setup instructions are provided in each project's readme)
- Make changes on a local feature branch. Always branch from dev.
- Push changes to remote feature branch and open pull requests against dev. Do not push directly to main/master, staging or dev!
- Assign pull requests to Liz for review
- After merge, delete your feature branch. Do not delete staging or dev! (Auto-delete can't be used because it deletes staging/dev)

### Deployment 
- Each project has main/master, staging and dev branches which deploy to prod, staging and dev environments via Github actions
- Dev and staging branches are deployed on merge; main/master branch is deployed when a new release is published
- Dev deploy: merge feature branch to dev
- Staging deploy: merge dev branch to staging branch
- Production deploy: merge staging branch to main/master and publish a release

## New projects
- Create dev and staging branches for all new projects. Make initial commits to dev.
- Include a readme with instructions for running locally. List all pre-requisites, such as software/packages needed.
- Apps that can't be run from static files should be containerized using Docker. Provide docker-compose file for running locally
- All apps must be configured to run in multiple environments (dev, staging, prod). Use environment variables to inject appropriate URLs, API endpoints, etc.
- Do not store sensitive info in code. For projects that use .env files, commit an example .env file, then .gitignore it to prevent exposing sensitive info.
- Include Github Actions files to deploy to dev, staging and production from dev, staging and main branches. Dev and staging should deploy on merge; main should deploy when a release is published.
- Any new infrastructure should be provisioned using Terraform in [new-deployment](https://github.com/ror-community/new-deployment). See [ROR infrastructure](https://github.com/ror-community/ror-developer-docs/wiki/ROR-infrastructure) for more info on infrastructure.

