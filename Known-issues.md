# Environnement variable for aws region

We try to use environnement variable for setting the region, so we try with AWS_REGION or AWS_DEFAULT_REGION like it said in the [doc](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-envvars.html). But on the build phase in docker the region is not known, so we hard-coded it in the 2 micro-services

# Lack of DTO

We didn't implement a DTO, thus not respecting the standards. The reason being that we focused on making the whole thing work first, and only then applying the standards. Due to the time constraints, we didn't feel like going through another cycle of implementing and testing, just for something that, at the end of the day, won't produce any change for anyone who uses the service. 

Ideally, it is definitely something that should be implemented. Not doing that will make the project way harder to maintain as it grows. It just isn't the primary focus on that sprint. 