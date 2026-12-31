- [YAML](https://en.wikipedia.org/wiki/YAML) is a data serialization language.
- Official website here: https://yaml.org/
- ## Practical
	- You can use [`yq`](https://github.com/mikefarah/yq) to inspect YAML files. For example:
		- Read a nested value:
		  ```
		  yq '.key1.key2' my_file.yaml
		  ```
		- Access items in a list:
		  ```
		  yq '.my_list[1].key1' my_file.yaml
		  ```
		- Filter items in a list:
		  ```
		  yq '.my_list[] | select(.is_cool == true) | .name' my_file.yaml
		  ```
		- List keys:
		  ```
		  yq '.my_dict | keys' my_file.yaml
		  ```