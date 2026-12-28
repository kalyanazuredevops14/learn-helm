install:
	@kubectl create ns roboshop
	@helm upgrade --install $(component_name) ./ -f values/$(component_name).yml -n roboshop

upgrade:
	@az aks get-credentials --resource-group denmark-east-dev --name roboshop-$(cluster_env) --overwrite-existing
	@helm upgrade --install $(component_name) ./ -f values/$(component_name).yml -n roboshop --set github_sha=$(github_sha) --create-namespace

all:
	@for component_name in cart catalogue frontend orders payment ratings shipping user; do  helm upgrade --install $$component_name ./ -f values/$$component_name.yml -n roboshop ; done

del:
	@for component_name in cart catalogue frontend orders payment ratings shipping user; do  helm uninstall $$component_name -n roboshop ; done
	@kubectl delete ns roboshop