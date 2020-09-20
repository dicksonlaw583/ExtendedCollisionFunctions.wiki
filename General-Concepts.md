## General Structure

All extended functions:
- Are named with an extra `_ext` after their built-in counterparts.
- Have the same return value as their built-in counterparts.
- Can take an array where their built-in counterparts would only accept an object ID, instance ID or special value (`self`, `other`, `all`, `noone`).
- Can optionally take a filtering script at the end (more details below)

### Examples of Extended Functions

| Built-in | Extended |
| :-- | :-- |
| `place_meeting(x, y, obj)` | `place_meeting_ext(x, y, objs, [suchthat])` |
| `instance_nearest(x, y, obj)` | `instance_nearest_ext(x, y, objs, [suchthat])` |
| `instance_position(x, y, obj)` | `instance_position_ext(x, y, objs, [suchthat])` |
| `collision_line(x1, y1, x2, y2, obj, prec, notme)` | `collision_line_ext(x1, y1, x2, y2, objs, prec, notme, [suchthat])` |
| `collision_point_list(x, y, obj, prec, notme, list, ordered)` | `collision_point_list_ext(x, y, objs, prec, notme, list, ordered, [suchthat])` |

## Multiple Objects/Instances

In addition to object IDs, instance IDs and special values (`self`, `other`, `all`, `noone`), the extended functions can also accept an array of these kinds of values in its `obj` argument. The collision check will then accept all of them as valid collision targets and act accordingly.

```
if (place_meeting_ext(x, y+1, [objGround, objTurtle])) {
    grounded = true;
}
```

## Optional `[suchthat]` Argument

The extended functions can also optionally take a filtering script, or a 2-entry array consisting of the filtering script and a behavioural parameter. When provided, it will be run for each colliding instance, and any instance for which the script returns false will be considered non-colliding.

A filtering script should take up to 3 arguments, in this order:

- The instance ID of the colliding instance
- The instance ID of the calling instance
- An additional behavioural parameter

**IMPORTANT**: **Do not** specify the filtering script with `()` at the end! If AutoComplete adds it in for you, remove it first!

### Example 1 (No Behavioural Parameter)

```
///@func isEnemy(it, me)
///@param it
///@param me
return argument[0].team != argument[1].team
```

```
// Die if colliding with a unit on the other team
if (place_meeting_ext(x, y, objUnit, isEnemy)) {
    instance_destroy();
}
```

### Example 2 (With Behavioural Parameter)

```
///@func isColour(it, me, colour)
///@param it
///@param me (unused)
///@param colour
return argument[0].colour == argument[2];
```

```
// Die if colliding with a purple unit
if (place_meeting_ext(x, y, objUnit, [isColour, c_purple])) {
    instance_destroy();
}
```
