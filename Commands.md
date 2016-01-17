# Commands

A Command is a SQiggL statement that has an Action and an [Expression](#expressions). Commands are used to perform manipulations to the query. For example a command with an `if` Action will conditionally include
text in your query.

Commands are surrounded by `{% }` in SQiggL queries.

SQiggL currently supports the following actions:

 action    | example
-----------|---------
`if`       | `{% if <boolean expression> } output this text {% endif }`
`unless`   | `{% unless <boolean expression> } output this text {% endunless }`
`else`     | `{% if <boolean expression> } output this {% else } output that {% endif }`
`for`      | `{% for <iterable expression> } output this {% endfor }`
`endif`    | *see `if` above*
`endunless`| *see `unless` above*
`endfor`   | *see `for` above*
`end`      | A generic `end` that works with all actions above.


`else` works with both `if` and `unless`.

*Notes:*
* An Action **must** be the first word in a command
* Only 1 action/expression pair may be defined in a single `{% }`. *Complex expressions are supported with some caveats. See [Expressions] for more details*
* The `%` character is the default but is customizable. See [Configuration](#configuration) for more information.
* Custom actions may be added to provide more features. See [Extensible](#extensible) for more information.