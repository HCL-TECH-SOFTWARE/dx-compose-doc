
# Docker Compose for HCL DX Compose

Developers with entitlements to HCL Digital Experience (DX) Compose 9.5 can additionally deploy for non-production purposes using [Docker Compose](https://docs.docker.com/compose/){target="_blank"}. This approach streamlines deployment and configuration of HCL DX Compose 9.5 components. For more information about Docker Compose, see the [Docker Compose documentation](https://docs.docker.com/compose/){target="_blank"}.  

## Deploying using Docker Compose

To deploy HCL DX Compose 9.5 using Docker Compose, refer to the following steps:

1. Download the Docker images for the HCL DX Compose 9.5 version you want to deploy. See [Download software](../../getting_started/download/index.md) for more information.

2. Find the HCL DX Compose 9.5 Docker Compose scripts, along with installation and configuration instructions for non-production use, which are published as-is in Github.com in the [DX Compose Docker Compose](https://github.com/HCL-TECH-SOFTWARE/dx-compose-docker-compose){target="_blank"} repository.

    You can find further instructions about how to use the DX Docker Compose scripts in the same repository.

3. Before starting WebEngine, provision deployment-local LTPA material from the Docker Compose repository:

	```bash
	./load.sh <path-to-image-archives>
	source ./set.sh
	./provision-ltpa.sh
	docker compose up -d
	```

	The provisioning script generates a random password and LTPA key file under `config/webengine/ltpa`. Re-running it preserves an existing complete pair. Partial state fails without replacement. The directory is ignored by Git and mounted read-only into WebEngine; generation uses a disposable container with an explicit command override. Do not copy these files into the image or commit them.

	Retain the LTPA directory across container recreation. For intentional rotation, generate into a new directory, update the bind mount, and recreate WebEngine and any other SSO participants.

	If the LTPA material is missing or incomplete, WebEngine fails during startup instead of using image-embedded credentials.

## HCLSoftware U learning materials

!!!note
	Access HCLSoftware U resources for free. [Log in](https://hclsoftwareu.hcl-software.com/login-page){target="_blank"} or [Sign up](https://hclsoftwareu.hcl-software.com/hclsoftwareu-signup){target="_blank"} to get started. If you have further questions, [Contact us](https://hclsoftwareu.hcl-software.com/contactus){target="_blank"} or check the [FAQ](https://hclsoftwareu.hcl-software.com/frequently-asked-questions){target="_blank"}.


For an introduction and a demo on DX deployment, go to [Deployment for Beginners](https://hclsoftwareu.hcl-software.com/component/axs/?view=sso_config&id=4&forward=https%3A%2F%2Fhclsoftwareu.hcl-software.com%2Fcourses%2Flesson%2F%3Fid%3D1479){target="_blank"}. Several deployment options are provided in the course.
