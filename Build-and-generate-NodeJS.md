Generation:
* `make tfgen build_nodejs`

Create new pulumi project and add ionoscloud plugin:

* `pulumi new typescript`
* `pulumi plugin install resource ionoscloud v1.0.0 -f /bin/pulumi-resource-ionoscloud`

Install NodeJS SDK:

* add node sdk in package.lock "@pulumi/ionoscloud": "file:../pulumi-ionoscloud/sdk/nodejs"
* `npm install`

Apply configuration:
* `pulumi up`