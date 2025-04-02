Generation:
* `make tfgen build_dotnet`

Create new pulumi project and add ionoscloud plugin:

* `pulumi new csharp`
* `pulumi plugin install resource ionoscloud v1.0.0 -f /bin/pulumi-resource-ionoscloud`

Install Python SDK:

* `dotnet nuget add source NUGET_DIRECTORY -n SOURCE_NAME` (name is not important, can be NUGET_DIRECTORY) (This step can be skipped if you run make install_dotnet_sdk instead of build_dotnet)
* `dotnet add package Pulumi.Ionoscloud --source /pulumi-ionoscloud/nuget/ --version 1.0.0`

Apply configuration:
* `pulumi up`