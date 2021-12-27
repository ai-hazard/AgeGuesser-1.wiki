# CI

* Endpoint testing (pytest) is run at each change detected in a pull request. [testing](https://github.com/ai-hazard/AgeGuesser-1/actions/workflows/testing.yaml/badge.svg)

# CD

* The backend Docker image is automatically built, published and deployed on the cluster each time a pull request is merged into the master branch.

* The models are automatically updated on the available nodes as soon as there is a new version of them.