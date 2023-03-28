## General Structure

All extended functions:
- Are named with an extra `_ext` after their built-in counterparts.
- Have the same return value as their built-in counterparts.
- Can take an array where their built-in counterparts would only accept an object ID, instance ID or special value (`self`, `other`, `all`, `noone`).
- Can optionally take a filtering script/method at the end (more details below)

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

```gml
if (place_meeting_ext(x, y+1, [objGround, objTurtle])) {
    grounded = true;
}
```

## Optional `[suchthat]` Argument

The extended functions can also optionally take a filtering script/method, or a 2-entry array consisting of the filtering script and a behavioural parameter. When provided, it will be run for each colliding instance, and any instance for which the script/method returns false will be considered non-colliding.

A filtering script/method should take up to 3 arguments, in this order:

- The instance ID of the colliding instance
- The instance ID of the calling instance
- An additional behavioural parameter

**IMPORTANT**: **Do not** specify the filtering script with `()` at the end! If AutoComplete adds it in for you, remove it first!

### Example 1 (Anonymous Method without Behavioural Parameter)

```gml
// Die if colliding with a unit on the other team
if (place_meeting_ext(x, y, objUnit, function(its, my) { return its.team != my.team; })) {
    instance_destroy();
}
```

### Example 2 (Script with Behavioural Parameter)

```gml
///@func isColour(it, me, col)
///@param it
///@param me (unused)
///@param col
function isColour(it, me, col) {
    return it.colour == col;
}
```

```gml
// Die if colliding with a purple unit
if (place_meeting_ext(x, y, objUnit, [isColour, c_purple])) {
    instance_destroy();
}
```
