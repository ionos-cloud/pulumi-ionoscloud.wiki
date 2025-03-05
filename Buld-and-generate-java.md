Generation:
* cd provider && go mod tidy && cd -
* make tfgen
* make generate_java

* Createa a java pulumi project
* pulumi new java
* mvn install


* build gradle jar locally
* Add to local project:
        <dependency>
            <groupId>com.pulumi.ionoscloud</groupId>
            <artifactId>sample</artifactId>
            <version>0.1</version>
            <scope>system</scope>
            <systemPath>path_to_local.jar</systemPath>
        </dependency>
* maven sync dependencies
* pulumi package add   /bin/pulumi-resource-ionoscloud 
* pulumi up