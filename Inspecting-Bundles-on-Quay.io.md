After pushing our operator bundle to Quay.io, you might want to verify what was actually pushed. You can do this using the following:
* Helm < 3.0 (https://github.com/helm/helm/releases)
* Helm Registry Plugin (follow instructions here: https://github.com/app-registry/appr-helm-plugin)

Once set up, you can retrieve the YAML file as follows:
```
$ helm registry pull quay.io/rh-jmc-team/container-jfr-operator-bundle
Pull package: rh-jmc-team/container-jfr-operator-bundle... 
./rh-jmc-team_container-jfr-operator-bundle_0.3.0
```