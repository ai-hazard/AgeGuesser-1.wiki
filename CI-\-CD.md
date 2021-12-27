# CI

* Endpoint testing (pytest) is run at each change detected in a pull request.<br> ![testing](https://github.com/ai-hazard/AgeGuesser-1/actions/workflows/testing.yaml/badge.svg)

# CD

* The backend Docker image is automatically built, published and deployed on the cluster each time a pull request is merged into the master branch. <br>![Deployment](https://github.com/ai-hazard/AgeGuesser-1/actions/workflows/build_and_deploy.yaml/badge.svg)


* The models are automatically updated on the available nodes as soon as there is a new version of them. <br>![Up-to-date models](https://github.com/ai-hazard/AgeGuesser-1/actions/workflows/update_models.yaml/badge.svg)
