This page is for server administrators.

Starting with version 2.0.0, NBTProxy supports a couple of NBT query commands. In order to enabled these you must first go into your `config.yml` and change the paths to `true` for the commands you wish to enable.

To enable everything your `config.yml` should look like this:
```yml
enabled-commands:
  read:
    item: true
    block: true
    entity: true
    file: true
  write:
    item: true
    block: true
    entity: true
    file: true
```

## Command Structure
The command looks like `/nbt <query_type> <query_target> [nbt_data | path]` all of which are explained below.
See:
* [query_type](#query-type)
* [query_target](#query-target)
* [nbt_data](#nbt_data)
* [path](#path)

### Query Type
The query type can be one of:

1. **`get` or `read`** - To take a look at the NBT tag that is on the target. Enabled for specific targets in the `read` section from the `config.yml`.
2. **`set` or `write`** - To completely overwrite the NBT tag on the target. Enabled for specific targets in the `write` section from the `config.yml`.
3. **`add`** - To add to the existing NBT tag on the target. This will overwrite tags with the same name. Enabled for specific targets in the `write` section from the `config.yml`.

### Query Target
The query target can be one of:

