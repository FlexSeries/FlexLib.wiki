# Description

The permission helper provides various utility methods related to checking permissions, including:

- Group inheritance without hooking into each individual permission plugin

# Configuration

The configuration for the permission helper is found in the plugin's base configuration file, `config.yml`

FlexLib accomplishes the inheritance checking with one of two methods:

## Permission-based Method *(recommended)*

One way that FlexLib checks inheritance is by simple permission checks. This requires you to edit your permission file to add a permission node for each group that serves as an identifier for that group.

```yaml
permission helper:
  inheritance:
    member:
      permission: 'flexlib.group.member'
    moderator:
      permission: 'flexlib.group.moderator'
    administrator:
      permission: 'flexlib.group.administrator'
```

This method is simpler, as the inheritance checking is handled by your permission plugin and you don't have to reconfigure the inheritance tree within FlexLib.

Alternatively, you can configure this method by providing a list of groups and permission nodes will be automatically assigned to each group. (`flexlib.group.(group)`)

```yaml
permission helper:
  inheritance:
  - member # flexlib.group.member
  - moderator # flexlib.group.moderator
  - administrator # flexlib.group.administrator
```

## Group Method

This method requires no modification of your permission file, but requires you to recreate your inheritance tree within FlexLib.

```yaml
permission helper:
  inheritance:
    member:
      groups: []
    moderator:
      groups:
      - member
    administrator:
      groups:
      - moderator
```