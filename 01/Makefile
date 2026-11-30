install:
	@helm upgrade --install $(component_name) ./ -f values/$(component_name).yml

all:
	@for component_name in cart catalogue frontend user payment shipping orders ratings; do helm upgrade --install $$component_name ./ -f values/$$component_name.yml ; done
