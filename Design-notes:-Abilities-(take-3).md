[Abilities (take 2)](https://github.com/codidact/docs/wiki/Functional-Spec:-Granting-Privileges-(Abilities)-(Take-2)) was an improvement, but there are still challenges.  Abilities based on Wilson scores for all time can be hard to earn; that one declined flag three years ago will haunt you forever on communities where you can't overwhelm it with hundreds of accepted flags.  We need a better way.

We did some initial exploration in [the GitHub issue for Abilities 2.0](https://github.com/codidact/qpixel/issues/1901) (which is really take 3 I guess).  We want to, for now, *supplement* the existing abilities with some new ones, and then we can look at migrating existing ones if the idea seems sound.  That way we don't disrupt anything but we do add some new capabilities.

The big idea here is to count not all-time Wilson score but "at least X% positive of the last N".  For example, at least 80% of the last 20 flags on comments to unlock comment curation, or at least 90% of the last 10 suggested edits to unlock adding related links.  Those numbers are just examples; as with existing abilities, these would be configurable.  We'll call these new parameters "recency thresholds".

## Backend approach

The existing abilities system actually has one ability that does not depend on Wilson scores: Moderator.  It's treated as an ability and you *could* set score requirements (please don't), but it's this sort of un-Wilson ability nestled in there with all the others, using the same infrastructure for ability pages, listing abilities on the user profile, etc.  It seems like we could hook into that.

Abilities are configured in `db/seeds/abilities.yml` with name, icon, summary, help text (linked file), and 3 score thresholds (can be `~`).  We'll need to extend this configuration to support recency thresholds.  The complication here is that it's hard to write a YAML spec for something as rich as what I described in our use cases.  At least initially, I propose to add a pair of fields, `recent_number_threshold` and `recent_percent_threshold`, and push all of the "business logic" into the ability code itself.  We might need a third field, `recent_threshold_doc`, to supply a string to show in the UI for the admin who's trying to set these values.  One implication of this is that an ability can be based on only one criterion; this wouldn't let us express "X% of last 10 flags and Y% of last 5 post scores".  I think that's ok; part of the point of these new abilities is to make them lighter-weight and perhaps more granular.  When it comes time to port existing abilities we might need to think about "compound abilities", but I'm really hoping to note it and move on for now.

Existing abilities are defined in that YAML file, which might give the impression that you can add new ones that way, but that's not true.  You couldn't, because you'd have no way from YAML to tell Qpixel what to *do* about those abilities.  For better or worse, we hardcode specific ability names in the controllers that apply them and the models that check them.  This will all be true of abilities defined via recency thresholds, too -- the code that decides whether you can [see recent comments](https://github.com/codidact/qpixel/issues/1650) would check a "curate_comments" ability.

There's code (and a scheduled job) to recalculate abilities, which ignores abilities that don't have any score thresholds to check (i.e. Moderator).  We'll need to extend or supplement this code to recalculate recency-threshold-based abilities too.


## UI needs

The existing abilities pages will need to work with these new ones too.  I don't know what that means for the "how do I earn this?" part of the page that shows your progress.  That seems to be pretty tied to posts, edits, and flags; what do we need to do to support recency thresholds?

There is an admin page for setting the thresholds for the Wilson abilities.  We need a (page? section? tab?) for configuring the threshold-based abilities.  This page should offer all and only abilities that have the `threshold` fields from the YAML configuration.  The existing UI should offer all and only abilities that don't.  We need to keep these separate.

The user mod tools "privileges" page supports granting, suspending, and revoking abilities (and other things like admin and staff status).  That page needs to work with the new abilities too.
