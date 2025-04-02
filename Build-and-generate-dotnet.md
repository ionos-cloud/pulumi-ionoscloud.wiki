Generation:
* cd provider && go mod tidy && cd -
* make tfgen
* make build_dotnet

* Createa a csharp pulumi project
* pulumi new csharp

This step can be skipped if you run make install_dotnet_sdk instead of build_dotnet
* dotnet nuget add source NUGET_DIRECTORY -n SOURCE_NAME (name is not important, can be NUGET_DIRECTORY)
* dotnet add package Pulumi.Ionoscloud --source /pulumi-ionoscloud/nuget/ --version 1.0.0

* pulumi plugin install resource ionoscloud v1.0.0 -f /bin/pulumi-resource-ionoscloud
* pulumi up
