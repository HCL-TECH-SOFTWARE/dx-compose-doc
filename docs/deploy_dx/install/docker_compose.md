
# Docker Compose for HCL DX Compose

Developers with entitlements to HCL Digital Experience (DX) Compose 9.5 can additionally deploy for non-production purposes using [Docker Compose](https://docs.docker.com/compose/){target="_blank"}. This approach streamlines deployment and configuration of HCL DX Compose 9.5 components. For more information, refer to the [Docker Compose documentation](https://docs.docker.com/compose/){target="_blank"}.  

## Deploying using Docker Compose

To deploy HCL DX Compose 9.5 using Docker Compose, perform the following steps:

1. Download the Docker images for the HCL DX Compose 9.5 version you want to deploy. For more information, refer to [Download software](../../getting_started/download/index.md).

2. Find the HCL DX Compose 9.5 Docker Compose scripts from the [DX Compose Docker Compose](https://github.com/HCL-TECH-SOFTWARE/dx-compose-docker-compose){target="_blank"} repository on GitHub. The scripts are published as-is for non-production use. The repository also contains installation and configuration instructions.

3. Provision deployment-local Lightweight Third-Party Authentication (LTPA) material before you start WebEngine. From the Docker Compose repository, run the following commands:

	```bash
	./load.sh <path-to-image-archives>
	source ./set.sh
	./provision-ltpa.sh
	docker compose up -d
	```

	The `provision-ltpa.sh` script generates a random password and an LTPA key file in the `config/webengine/ltpa` directory. The script uses a disposable container to generate these files. Git ignores this directory, and WebEngine mounts it as read-only.

	- If a complete password and key pair already exists, the script keeps it when you run the script again.
	- If only one of the two files exists, the script stops with an error and does not replace the existing file.

	!!!note
		- Do not copy the generated files into the image or commit to source control.
		- Retain the LTPA directory when recreating containers. To rotate the LTPA material, generate the files in a new directory, update the bind mount to point to the new directory, and recreate WebEngine and any other single sign-on (SSO) participants.
		- If the LTPA material is missing or incomplete, WebEngine fails during startup. WebEngine does not fall back to credentials embedded in the image.

## HCLSoftware U learning materials

!!!note
	Access HCLSoftware U resources for free. [Log in](https://hclsoftwareu.hcl-software.com/login-page){target="_blank"} or [Sign up](https://hclsoftwareu.hcl-software.com/hclsoftwareu-signup){target="_blank"} to get started. If you have further questions, [Contact us](https://hclsoftwareu.hcl-software.com/contactus){target="_blank"} or check the [FAQ](https://hclsoftwareu.hcl-software.com/frequently-asked-questions){target="_blank"}.


For an introduction and a demo on DX deployment, go to [Deployment for Beginners](https://hclsoftwareu.hcl-software.com/component/axs/?view=sso_config&id=4&forward=https%3A%2F%2Fhclsoftwareu.hcl-software.com%2Fcourses%2Flesson%2F%3Fid%3D1479){target="_blank"}. Several deployment options are provided in the course.
