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

# Developer Documentation

As a developer, you can take advantage of the inheritance checking via a few simple methods available in the [```PermissionHelper```](https://github.com/FlexSeries/FlexLib/blob/develop/src/main/java/me/st28/flexseries/flexlib/permission/PermissionHelper.java) class.

## Check if a player is in a group

You can check if a player is in a group using `PermissionHelper.isPlayerInGroup(Player player, String group, boolean checkInheritance)`, which returns `true` if the player is in the specified group. If `checkInheritance` is true, then the method will return `true` if the player is in a group that inherits from the specified group.

### Examples

Assuming player "Notch" is in group Member+ (inherits from Member):
```java
Player player = Bukkit.getPlayer("Notch");

PermissionHelper.isPlayerInGroup(player, "Member", true); // returns true since Member+ inherits from Member
PermissionHelper.isPlayerInGroup(player, "Member", false); // returns false since checkInheritance is false
PermissionHelper.isPlayerInGroup(player, "Member+", true/false); // returns true since the player is in the group
```

## Get the highest group a player is in

You can also retrieve the top group a player is in within a set of provided groups using the `PermissionHelper.getTopGroup(Player player, List<String> groups, String defaultGroup)` method.  This method returns a `String` representing the highest level group contained in `groups` that the player is a part of.  If the `groups` list does not contain any groups that the player is in, `defaultGroup` will be returned instead.

This method currently always checks for inheritance.

### Examples

Assuming player "Notch" is in group Member+ and player "Dinnerbone" is in group Moderator (doesn't inherit):
```java
Player playerNotch = Bukkit.getPlayer("Notch");
Player playerDinnerbone = Bukkit.getPlayer("Dinnerbone");
List<String> groups = Arrays.asList("Member", "Member+", "Admin");

PermissionHelper.getTopGroup(playerNotch , groups, "Member"); // returns "Member+"
PermissionHelper.getTopGroup(playerDinnerbone, groups, "Member"); // returns "Member" since groups doesn't contain Moderator
```