# Setting up Tenant File App for Local Development

## Tools/SDKs

- dotnet: Required to compile and run the API. Download [here](https://dotnet.microsoft.com/download)
- nvm: A highly recommended version manager for node. Download [here](https://github.com/nvm-sh/nvm)
  - If you don't use nvm, then acquiring node directly is required. Download [here](https://nodejs.org/en/download/)

Development on the backend requires:
- Docker: Used for having a more easily setup postgres development environment. Install from [here](https://docs.docker.com/get-docker/)
- gcloud: A recommended tool to interact with the google cloud platform. Instruction to install are [here](https://cloud.google.com/sdk/docs#install_the_latest_cloud_tools_version_cloudsdk_current_version)

## Answered Questions:

### How do I use firebase locally?

https://github.com/open-austin/BASTA-tfwa/pull/22

### What should be displayed immediately after logging in? (for organizers)

### If phone number matches multiple individuals, what should we do with the data?

Currently, if a message is received from a number that matches multiple accounts, the message and attached images are added to the accounts of all Tenants with that phone number listed.

### Are organizers assigned specific tenants, or do they have "global" access to all tenants?

Organizers are assigned to a property and work with a tenants association with a property, however any organizer can access any image.

### How do organizers triage information? Do they operate on a most recent photo/data basis? Are all images actionable items?