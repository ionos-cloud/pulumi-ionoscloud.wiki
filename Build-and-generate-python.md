Generation:
* cd provider && go mod tidy && cd -
* make tfgen
* make build_python

* Createa a python pulumi project
* pulumi new python
* add a requirements.txt file in the testing directory with the location of the generated sdk ../pulumi-ionoscloud/sdk/python
* python -m pip install -r requirements.txt

* pulumi package add   /bin/pulumi-resource-ionoscloud 
* pulumi up