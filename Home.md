# Welcome to the freesound-datasets wiki!

### Open the python shell:
`docker-compose run --rm web python manage.py shell_plus`

**NOTE**: We use python3 :)

***

### Some Django shell commands:

#### Retrieve categories:

* Retrieve all the non omitted categories:
`TaxonomyNode.objects.filter(omitted=False)`

* Retrieve all the beginner categories:
`TaxonomyNode.objects.filter(beginner_task=True)`

* Retrieve all the advanced categories:
`TaxonomyNode.objects.filter(advanced_task=True)`

Then you can iterate though the _QuerySet_ as if it was a python list, and get some information.
```
qs = TaxonomyNode.objects.filter(advanced_task=True)
for taxonomy_node in qs:
    print(taxonomy_node.name)
```

#### Write a file:
Files have to be written on a folder that is mounted to an accessible folder (e.g. _/mnt/vmdata/asplab-web/asplab-shared/freesound-datasets/fsdatasets_releases:/fsdatasets_releases/_)
```
advanced_categories_dict = {
    node.node_id: 
    {
        'name': node.name, 
        'examples': node.list_freesound_examples,
        'num_ground_truth_annotations': node.num_ground_truth_annotations
    } 
    for node in TaxonomyNode.objects.filter(advanced_task=True)
}

json.dump(advanced_categories_dict, 
          open('/fsdatasets_releases/advanced_categories_dict.json', 'w'))
```
The json will be available at _/mnt/vmdata/asplab-web/asplab-shared/freesound-datasets/fsdatasets_releases/advanced_categories_dict.json_