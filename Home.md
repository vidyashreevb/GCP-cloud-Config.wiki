Welcome to the GCP-cloud-Config wiki!
Link:https://medium.com/swlh/kubernetes-configmap-confuguration-and-reload-strategy-9f8a286f3a44

Step 1:add dependency :
```
<dependency>
 <groupId>org.springframework.cloud</groupId>
 <artifactId>spring-cloud-starter-kubernetes-config</artifactId>
 </dependency>
```
step 2:

include in bootstrap.yml
```
spring:
  profiles: kuberantes
  cloud:
    kubernetes:
      config:
        enabled: true
        namespace: default
        sources:
          - name: minikube-sample
      reload:
       enabled:true
       statergy: restart_context

management:
  endpoint:
    restart:
      enabled: true
    refresh:
      enabled: true
```
step3: remove all environment specific application.yml files from application 
step4: add all the config files in configrepo
step5:add role and role binding in service account kubernates.. RBAC file and run spinnaker rule pipeline
step 6: modify the application spinnekar pipeling side car changes
```
           "pod Annotation"{
...
}
```




