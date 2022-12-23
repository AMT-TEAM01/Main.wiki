# Environnement variable for aws region

We try to use environment variable for setting the region, so we try with AWS_REGION or AWS_DEFAULT_REGION like it said in the [doc](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-envvars.html). But on the build phase in docker the region is not known, so we hard-coded it in the 2 micro-services

# Lack of DTO

We didn't implement a DTO, thus not respecting the standards. The reason being that we focused on making the whole thing work first, and only then applying the standards. Due to the time constraints, we didn't feel like going through another cycle of implementing and testing, just for something that, at the end of the day, won't produce any change for anyone who uses the service. 

Ideally, it is definitely something that should be implemented. Not doing that will make the project way harder to maintain as it grows. It just isn't the primary focus on that sprint. 

# Lack of proper testing for the Main

Currently the main app lacks a separated testing module. We decided going against the implementation of additional tests, as we deem it redundant. Managing to make the current Main run in the IDE and display its "It works" message is functionally identical to doing `mvn test`. It is obviously not something that should be the norm. If the Main app were to actually become something else than "upload an image, analyze it and upload the result", the tests would be welcome. It would require more code, and refactoring the code would also come with the danger of breaking it. Having tests there wouldn't just be welcome, but necessary to spare everyone a lot of time.

In short, no tests because the scope is too small to be worth it. If the scope would grow, converting the current Main app into tests wouldn't take too long and would be way more useful.

# Hardcoded bucketname in the micro-services

We use a hard-coded bucket name in the code of the micro-services, it would be a better idea to pass the bucketname as a parameter of the executable. With that it would be more flexible. 
