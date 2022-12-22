# Environnement variable for aws region

We try to use environnement variable for setting the region, so we try with AWS_REGION or AWS_DEFAULT_REGION like it said in the [doc](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-envvars.html). But on the build phase in docker the region is not known, so we hard-coded it in the 2 micro-services