install:
	@kubectl create ns roboshop
	@helm upgrade --install $(component_name) ./ -f values/$(component_name).yml -n roboshop

upgrade:
	@helm upgrade --install $(component_name) ./ -f values/$(component_name).yml -n roboshop

all:
	@for component_name in cart catalogue frontend orders payment ratings shipping user; do  helm upgrade --install $$component_name ./ -f values/$$component_name.yml -n roboshop ; done

del:
	@for component_name in cart catalogue frontend orders payment ratings shipping user; do  helm uninstall $$component_name -n roboshop ; done
	@kubectl delete ns roboshop