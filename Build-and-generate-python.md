Generation:
* make build_python

* Createa a python pulumi project
* pulumi new python

* add a requirements.txt file in the testing directory with the location of the generated sdk ../pulumi-ionoscloud/sdk/python
* source venv/bin/activate and python -m pip install -r requirements.txt or pulumi install (make sure the python in the venv is the correct version, otherwise create a new venv, python3.11 -m venv venv)

* pulumi plugin install resource ionoscloud v1.0.0 -f /bin/pulumi-resource-ionoscloud
* pulumi up